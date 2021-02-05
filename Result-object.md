## ControllerResult

When calling controller `ControllerResult` or `ControllerResult<T>` is returned. This object contains following properties:
```csharp
public HttpResponseMessage HttpResponseMessage { get; }
public string ResultAsString { get; }
public HttpStatusCode StatusCode { get; }
public bool IsSuccessStatusCode //..
public bool IsRedirectStatusCode //..
public bool IsClientErrorStatusCode //..
public bool IsServerErrorStatusCode //..
```
ControllerResult<TResult> contains one more property.
```csharp
// Deserializes result to type TResult. 
// If response.IsSuccessStatusCode is false throws an exception. 
// If deserialization fails throws an exception.
public TResult Result => GetResultOrThrow();
```