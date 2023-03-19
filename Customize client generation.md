# Customize client generation

## Standard HttpResponseMessage

`[GenerateClient]` has one optional parameter called `UseHttpResponseMessageAsReturnType`. When
this parameter is set to `true` ridge generates methods which returns standard `HttpResponseMessage`
instead of `HttpCallResponse`.

## Add parameter to action with AddParameterToCaller attributed

**Controller** can be decorated with attribute `[AddParameterToClient]`.
This attribute adds parameter to all methods of generated client.

Let's say that we have action which reads query parameters from `HttpContext`:

```csharp
[HttpPost("ReadQueryParameterFromHttpContext")]
public string ReadQueryParameterFromHttpContext()
{
    return HttpContext.Request.Query["exampleParameter"];
}
```

Ridge generates method `CallReadQueryParameterFromHttpContext()` which doesn't expect any parameters
because the action which was used to generate client method also doesn't contain any parameters.

To add the parameter we can use `[AddParameterToClient]`:

```csharp
[GenerateClient] 
[AddParameterToClient(typeof(string), "exampleParameter", ParameterMapping.MapToQueryOrRouteParameter, Optional = true)]
public class ExamplesController : Controller
{
    [HttpPost("ReadQueryParameterFromHttpContext")]
    public string ReadQueryParameterFromHttpContext()
    {
        return HttpContext.Request.Query["exampleParameter"];
    }
}
```

Attribute has following parameters:

* `parameterType` — type of parameter which will be added to client method
* `parameterName` — name of parameter which will be added to client method
* `parameterMapping` — decides how the parameter will be mapped to request
* `optional` — if true parameter is optional

Parameter mapping can have one of the following values:

* None — parameter must be mapped manually using custom `HttpRequestFactoryMiddleware` // TODO odkaz.
* MapToQueryOrRouteParameter - parameter is added to route or query. Key is equivalent to the name of parameter in
  client. If key matches any route parameter it is added to route, otherwise it is added to query.
* MapToBody - parameter is set as body
* MapToHeader - parameter is added to headers. Key is equivalent to the name of parameter in client.

Test can use the newly added parameter:

```csharp
[Test]
public async Task ParameterAddedByRidge()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge();

    var httpClient = webApplicationFactory.CreateClient();
    var examplesControllerCaller = new ExamplesControllerClient(httpClient, webApplicationFactory.Services);
    
    // controller finds header by it's name and returns it's value
    var response = await examplesControllerCaller.ReadQueryParameterFromHttpContext(exampleParameter: "value");
    Assert.AreEqual("value", response.Result);
}
```

## Transform parameter with TransformActionParameter attribute

`TransformActionParameter` can be used to decorate **controller**. This attribute
changes the type and/or name of all parameters which match the chosen type.

`TransformActionParameter` is most often used in combination
with [custom model binder](https://learn.microsoft.com/en-us/aspnet/core/mvc/advanced/custom-model-binding).
For example let's say we have the following controller and model binder:

```csharp
[HttpGet("CallWithCustomModelBinder")]
public ActionResult<string> WithCustomModelBinder(
    [ModelBinder(typeof(BindCountryCodeFromQueryOrHeader))] CountryCode countryCode)
{
    return countryCode.Value;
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

Generated method for this action contains single parameter `CountryCode`.
This parameter is by default mapped to request body according to request generation rules (//TODO odkaz).
Problem is that CustomBinder which was used excepts the parameter as string and it excepts
the parameter to be present in header or query parameter.

We could solve this problem by custom `HttpRequestFactoryMiddleware` which would remove the parameter from body
and then pass it as string to header or query.

Simpler way to achieve the same result is to use transformer which changes `CountryCode` parameter to `string`:

```csharp
[GenerateCaller]
[TransformActionParameter(fromType: typeof(CountryCode), toType: typeof(string), ParameterMapping.MapToHeader)]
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
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge();
    var ridgeHttpClient = webApplicationFactory.CreateClient();
    var examplesControllerClient = new ExamplesControllerClient(ridgeHttpClient, webApplicationFactory.Services);

    var response = await examplesControllerClient.ReturnCountryCode("cs-CZ");
    Assert.AreEqual("cs-CZ", response.Result);
}
```

`[TransformActionParameter]` has folowing parameters:

* `fromType` — parameters matching this type are transformed.
* `toType` — type which will be used generated in client for this parameter.
* `parameterMapping` — specifies how is the parameter going to used when calling application request.
* `GeneratedParameterName` (optional) — can be used to change parameter name.
* `Optional` (optional) — if true then the parameter in client will be optional.

Parameter mapping can have one of the following values:

* None — parameter must be mapped manually using custom `HttpRequestFactoryMiddleware` // TODO odkaz.
* MapToQueryOrRouteParameter - parameter is added to route or query. Key is equivalent to the name of parameter in
  client. If key matches any route parameter it is added to route, otherwise it is added to query.
* MapToBody - parameter is set as body
* MapToHeader - parameter is added to headers. Key is equivalent to the name of parameter in client.

### Removing parameters

`[TransformActionParameter]` can also remove parameters. To remove parameter set the `toType` parameter to `void`.
For example to remove all parameters of type string you can use:
`[TransformActionParameter(typeof(string), typeof(void), ParameterMapping.None)]`
