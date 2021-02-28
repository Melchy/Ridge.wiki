# Not supported features

* Only methods returning `Task` are supported. To support methods without `Task` Ridge would have to use sync over async which can cause deadlocks.

* Json is only supported format. (With one exception - if you use FromForm the format is automaticly switched to application/x-www-url-formencoded). If you need diffrent format feel free to implement custom PreCallMiddleware.
* `[FromQuery]` with array of complex arguments is not currently supported.

Example:

```csharp
public virtual ControllerResult NotSupported([FromQuery] IEnumerable<ComplexArgument> complexArguments){
   //..
}
```

* Complex types with `[FromXXX]` attributes are not supported:

Example:

```csharp
public virtual ControllerResult NotSupported(Mixed mixed){
   //..
}


public class Mixed
{
    [FromBody]
    public string BodyName { get; set; }
    [FromHeader]
    public string HeaderName { get; set; }
}
```
