## Controller tests

* All kinds of parameters are supported. With only one known exception which is [FromQuery] with array of complex arguments.

Example:
```csharp
public virtual ControllerResult NotSupported([FromQuery] IEnumerable<ComplexArgument> complexArguments){
   //..
}
```
* Json is only supported format. (With one exception - if you use FromForm the format is automaticly switched to application/x-www-url-formencoded)
* Dynamic routing
* Complex types with [FromXXX] attributes are not supported:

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