## ControllerResult

When calling controller `ControllerResult` or `ControllerResult<T>` is returned. This object contains following properties:
```csharp
HttpResponseMessage
ResultAsString
StatusCode
IsSuccessStatusCode
IsRedirectStatusCode
IsClientErrorStatusCode
IsServerErrorStatusCode
```
ControllerResult<T> contains one more property.
```csharp
// Deserializes result to type T. 
// If response.IsSuccessStatusCode is false throws an exception. 
// If deserialization fails throws an exception.
Result

```