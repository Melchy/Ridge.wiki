## ControllerResult

When calling controller `ControllerResult` or `ControllerResult<T>` is returned. This object contains following properties:
```csharp
var response = testController.ReturnGivenNumber(10);
response.HttpResponseMessage
response.ResultAsString
response.StatusCode
response.IsSuccessStatusCode
response.IsRedirectStatusCode
response.IsClientErrorStatusCode
response.IsServerErrorStatusCode
```
ControllerResult<T> contains one more property.
```csharp
// Deserializes result to type T. 
// If response.IsSuccessStatusCode is false throws an exception. 
// If deserialization fails throws an exception.
response.Result

```