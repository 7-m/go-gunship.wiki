
# Concepts

## `RawRequest`, `RawResponse` and `RawExchange`
- `RawRequest` and `RawResponse` are used to represent requests and response right from the source. For example from a HAR file or cURL's. `RawRequest` and `RawResponse` are just interfaces, so a concrete implementation is required depending on the use case. Currently gunship has an implementation for HTTP. This can be extended to other 
- `RawExchange` represent a pair of `RawRequest` and `RawResponse
- `RawRequest` and `RawResponse` define an API to set and access `[]ExecutionRequestProcessor` and `[]ExectuionResponseProcessor` respectively. These are used during execution of `CompiledRequests` for the purpose of substituting templates with literals or extraction of literals etc.
- `RawRequest` and `RawResponses` are expected to be mutable as they will be mutated by `RequestProcessors` and `ResponseProcessors`

![Gunship Components](./images/gunship-interfaces-Components.svg "Gunship Components")

