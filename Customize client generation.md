### Standard HttpResponseMessage

`[GenerateCaller]` has one optional parameter called `UseHttpResponseMessageAsReturnType`. When
this parameter is set to `true` ridge generates methods which returns standard `HttpResponseMessage`
instead of `HttpCallResponse`.

## Customisation

## Customizing caller generation

Attributes `[AddParameterToCaller]` and `[TransformParameterInCaller]` can be used to
customize caller generation process.

### AddParameterToCaller

Controller can be decorated with attribute `[AddParamterToCaller]`. This attribute adds parameter to all methods of
generated caller.

Let's say that we have controller which reads query parameters from `httpContext` instead of binding them to
method parameter:

```csharp
[HttpPost("ReadQueryParameterFromHttpContext")]
public async Task<string> ReadQueryParameterFromHttpContext()
{
    return HttpContext.Request.Query["ExampleQueryParameter"];
}
```

Ridge now generates method `CallReadQueryParameterFromHttpContext()` which does not expect any parameters
because the action does not contain any parameters.

To add the parameter we can use `[AddParameterToCaller]`:

```csharp
[GenerateCaller]
[AddParameterToCaller(typeof(string), "GeneratedParameter", ParameterMapping.MapToQueryOrRouteParameter, Optional = true)]
public class ExamplesController : Controller
{
    [HttpGet("ReadQueryParameterFromHttpContext")]
    public async Task<string> ReadQueryParameterFromHttpContext()
    {
        return HttpContext.Request.Query["GeneratedParameter"];
    }
}
```

Test can use the newly added parameter:

```csharp
[Test]
public async Task ParameterAddedByRidge()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>();

    var ridgeHttpClient = webApplicationFactory.CreateRidgeClient();
    var examplesControllerCaller = new ExamplesControllerCaller(ridgeHttpClient);

    // controller finds header by it's name and returns it's value
    var response = await examplesControllerCaller.CallReadQueryParameterFromHttpContext(GeneratedParameter: "queryParameterValue");
    Assert.AreEqual("queryParameterValue", response.Result);
}
```

`AddParameterToCaller` requires three parameters - type, name, and mapping and one optional parameter which specifies if
the parameter is optional or required.
Parameter mapping can have one of four values - None, MapToQueryOrRouteParameter, MapToBody, MapToHeader. All of these
values

* None - parameter must be mapped manually using custom `HttpRequestFactoryMiddleware`.
* MapToQueryOrRouteParameter - parameter is added to route or query. Key is equivalent to the name of parameter in
  caller.
* MapToBody - parameter is set as body
* MapToHeader - parameter is added to headers. Key is equivalent to the name of parameter in caller.

If we specified ParameterMapping.None it the previous test we would have to create
custom `HttpRequestFactoryMiddleware`:

```csharp
public class MapQueryParameterHttpRequestFactoryMiddleware : HttpRequestFactoryMiddleware
{
    public override Task<HttpRequestMessage> CreateHttpRequest(
        IRequestFactoryContext requestFactoryContext)
    {
        var parameterValue = requestFactoryContext.ParameterProvider
           .GetCallerParameters()
           .GetValueByNameOrDefault<string>("GeneratedParameter");
        if (string.IsNullOrEmpty(parameterValue))
        {
            return base.CreateHttpRequest(requestFactoryContext);
        }
        
        requestFactoryContext.UrlGenerationParameters["GeneratedParameter"] = parameterValue;
        return base.CreateHttpRequest(requestFactoryContext);
    }
}
```

And then we have to use this `MapQueryParameterHttpRequestFactoryMiddleware` in the test:

```csharp
webApplicationFactory.AddHttpRequestFactoryMiddleware(new MapQueryParameterHttpRequestFactoryMiddleware());
```

### TransformParameterInCaller

`TransformParameterInCaller` can be used to decorate controller. This attribute
changes the type and/or name of all parameters which match the chosen type.

`TransformParameterInCaller` is most often used in combination
with [custom model binder](https://learn.microsoft.com/en-us/aspnet/core/mvc/advanced/custom-model-binding).
For example let's say we have the following controller and model binder:

```csharp
[GenerateCaller]
public class ExamplesController : Controller
{
    [HttpGet("CallWithCustomModelBinder")]
    public ActionResult<string> CallWithCustomModelBinder(
        [ModelBinder(typeof(BindCountryCodeFromQueryOrHeader))] CountryCode countryCode)
    {
        return countryCode.Value;
    }
}

public class BindCountryCodeFromQueryOrHeader : IModelBinder
{
    public Task BindModelAsync(
        ModelBindingContext bindingContext)
    {
        // Get value from query or header
        var str = bindingContext.ActionContext.HttpContext.Request.Headers["countryCode"].FirstOrDefault() ?? 
                  bindingContext.ActionContext.HttpContext.Request.Query["countryCode"].FirstOrDefault();
        
        bindingContext.Result = ModelBindingResult.Success(str == null ? null : new CountryCode(str));
        return Task.CompletedTask;
    }
}

public class CountryCode
{
    public string Value { get; }

    public CountryCode(
        string value)
    {
        Value = value;
    }
}
```

Ridge generates caller for this method which takes parameter `CountryCode`.
This parameter is by default added to request body according to request generation rules (//TODO odkaz).
Problem is that CustomBinder which was used in previous example excepts the parameter as string and it excepts
the parameter to be present in header or query parameter.

We could solve this problem by custom `HttpRequestFactoryMiddleware` which would remove the parameter from body
and then pass it as string to header or query.

Simpler way to achieve the same result is to use transformer which changes `CountryCode` parameter to `string`:

```csharp
[GenerateCaller]
[TransformParameterInCaller(fromType: typeof(CountryCode), toType: typeof(string), ParameterMapping.MapToQueryOrRouteParameter)]
public class ExamplesController : Controller
{
    [HttpGet("CallWithCustomModelBinder")]
    public ActionResult<string> WithCustomModelBinder(
        [ModelBinder(typeof(BindCountryCodeFromQueryOrHeader))] CountryCode countryCode)
    {
        return countryCode.Value;
    }
}
```

With this change Ridge generates method `CallWithCustomModelBinder` which takes parameter `string countryCode`
instead of `CountryCode countryCode`. We can now write test which calls this action:

```csharp
[Test]
public async Task CustomModelBinderTest()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>();

    var ridgeHttpClient = webApplicationFactory.CreateRidgeClient();
    var examplesControllerCaller = new ExamplesControllerCaller(ridgeHttpClient);

    // controller finds header by it's name and returns it's value
    var response = await examplesControllerCaller.CallWithCustomModelBinder("cs-CZ");
    Assert.AreEqual("cs-CZ", response.Result);
}
```

If you would like to test mapping from query and from header you could set `ParameterMapping` to `None` and then write
custom `HttpRequestFactoryMiddleware` which would map the parameter to header or query based on setting.

`[TransformParameterInCaller]` takes three required parameters `fromType`, `toType`, `parameterMapping` and two
optional `GeneratedParameterName`, `Optional`.
`fromType` specifies which parameters will be transformed. `toType` specifies the final type of this parameter which
will be generated in caller.
`parameterMapping` specifies how is the parameter going to be used when generating request.
`GeneratedParameterName` can be used to change the parameter name.  `Optional` can be used to specify if the generated
parameter will be optional.

#### Removing parameters

`[TransformParameterInCaller]` can also remove parameters. To remove parameter set the `toType` to `void`.
For example to remove all parameters of type string you can use:
`[TransformParameterInCaller(typeof(string), typeof(void), ParameterMapping.None)]`

#### Changing default mapping

If you want to change parameter mapping without writing custom `HttpRequestFactoryMiddleware` then you can transform the
parameter to the same type
as it is defined in controller and set custom `ParameterMapping`.
