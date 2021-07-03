
# Concepts
Gunship is divided into 2 phases:
- Correlation
- Execution
  
The below image describe the core set of structs / interfaces.  
  ![Gunship Components](./images/gunship-interfaces-Components.svg "Gunship Components")
  
## Correlation
The correlation phase consists  of relating dynamic data across a sequence of exchanges (request and response pair). This is done so that during execution, Gunship knows the data extracted from a response will be used in which subsequent request. For example if the response of a login request is an authorization token, we need to make it known to Gunship, that, along with which subsequent request should it be sent.
### `RawRequest`, `RawResponse` & `RawExchange`
- `RawRequest` & `RawResponse` are used to represent requests and response right from the source. For example from a HAR file or cURL's. `RawRequest` and `RawResponse` are just interfaces, so a concrete implementation is required depending on the use case. Currently, Gunship has an implementation for HTTP. This can be extended to other protocols.
- `RawExchange` represents a pair of `RawRequest` and `RawResponse.
- `RawRequest` and `RawResponse` define an API to set and access `[]ExecutionRequestProcessor` and `[]ExectuionResponseProcessor` respectively. These are used during execution of `CompiledRequests` for the purpose of substituting templates with literals or extraction of literals etc.
- `RawRequest` and `RawResponses` are expected to be mutable as they will be mutated by `RequestProcessors` and `ResponseProcessors` of `Template`

### `Template`
`Template` is based on 3 core interfaces :
- `matcher` : Is a predicate used to determine whether to process an `Exchange` or not. The below request and response processors are applied only if they match the predicate.
  

- `requestProcessors` : Contains a single method `ProcessRequest(req RawRequest, ctx map[string]map[string]string)` which mutates a `RawRequest`, for example to parameterize a literal (ex. replacing an authorization header value with a variable). Along with mutating the `RawRequest`, a `RequestProcessor` may also add an `ExecutionRequestProcessor` to the `RawRequest` which, keeping the example in mind, replaces the variable back again with a literal during the execution of a performance test.


- `responseProcessors` : Contains a single method `ProcessResponse(resp RawResponse, ctx map[string]map[string]string)` which can be used to extract data from a response, for example, to add a `ExectionResponseProcessor` which will extract the id of a newly created person from a JSON response during execution of a performance test.
  

- The context ` ctx map[string]map[string]string` is a shared map used to store variable names and their literal values. The type is such to facilitate multiple variables of the same type, for ex. consider multiple person id's that need to be extracted, we might create just a single template to extract them all but, we need to treat them separately as follows 
    ```json
    {
        "PERSONID" : {
            "10001" : "PERSONID0",
            "10002" : "PERSONID1",
            "10003" : "PERSONID2",
            "10004" : "PERSONID3"
        }
    }
    ```
  While correlating, the `ctx` is created once and shared across all `Templates`. 


- `errorHandler` : `ErrorHandler` are mapped directly to a `CompiledRequest`. As the name suggests it's used to handle error at both application level (ex. 401, 404, 500 in HTTP) and transport level. It declares a method `HandleError(e error, response interface{}, xchgCtx, ctx map[string]interface{}, defaultErrorHandler ErrorHandler)`. An additional `defaultErrorHandler` is passed for convenience. The `defaultErrorHandler` is configured by the caller of `Execute()`.

The image below represents the correlation flow.
  
![Correlation Flow](./images/gunship-interfaces-Correlation.svg)
## Execution
After all `RawExchange`'s have been processed using `Correlate()`, the result is a `[]CompiledRequest` ready for execution. 
### CompiledRequest & Executors
-  `CompiledRequest`s contain parametrized request information along with execution pre/post-processors for replacing/extracting data. An `Executor` applies `ExecutionRequestProcessor` to each `CompiledRequest` executes them and then applies `ErrorHandler` & `ExectuionResponseProcessor` to the response. It always operates on a copy of the `CompiledRequest` and never mutates the original copy. This is to prevent race conditions and the need for synchronization at the cost of additional garbage. `Executor` also accepts   `[]RequestProcessors` and `[]ResponseProcessors` to aid in implementing cross-cutting concerns like logging, metric collection or to alter execution for ex. add timers, debug context by peeking into the session context etc.


