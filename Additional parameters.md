# Additional parameters

Additional parameters can be used to pass additional
information to [`HttpRequestFactoryMiddleware`](TODO).

## Use of AdditionalParameters

Let's say we have the following endpoint:

```csharpa
[HttpGet("ReadAgeFromHttpContext")]
public async Task<string> ReadAgeFromHttpContext()
{
    return HttpContext.Request.Query["age"];
}
```

No parameter is generated in client for `age` because action doesn't define any parameters (see more about client
generation [here](TODO)). We can use optional parameter named `additionalParameters` which is added to all client
methods.
Following example shows test which uses `additionalParameters`:

```csharp
[Test]
public async Task AdditionalParameter()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge(x =>
    {
        x.HttpRequestFactoryMiddlewares.Add(new SetAgeFromAdditionalParameter());
    });
    var ridgeHttpClient = webApplicationFactory.CreateClient();
    var examplesControllerClient = new ExamplesControllerClient(ridgeHttpClient, webApplicationFactory.Services);
    
    var response = await examplesControllerClient.ReadAgeFromHttpContext(additionalParameters: new AdditionalParameter("age", 10));

    Assert.AreEqual(10, response.Result);
}
```

To make this test work we also need to add [`HttpRequestFactoryMiddleware`](TODO) which will use additional parameter:

```csharp
public class SetAgeFromAdditionalParameter : HttpRequestFactoryMiddleware
{
    public override Task<HttpRequestMessage> CreateHttpRequest(
        IRequestFactoryContext requestFactoryContext)
    {
        var ageParameter = requestFactoryContext.ParameterProvider
           .GetAdditionalParameters()
           .GetParameterByNameOrThrow("age")
           .GetValueOrThrow<int>();

        
        requestFactoryContext.UrlGenerationParameters["age"] = ageParameter.ToString();
        
        return base.CreateHttpRequest(requestFactoryContext);
    }
}
```

## Predefined AdditionalParameters

Ridge offers predefined `AdditionalParameters` which are automatically mapped to headers,
query parameters, route parameters or body.

Previous example can be rewritten in the following way:

```csharp
[Test]
public async Task PredefinedAdditionalParameters()
{
    // Notice that you don't need to add any middleware
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge();
    var ridgeHttpClient = webApplicationFactory.CreateClient();
    var examplesControllerClient = new ExamplesControllerClient(ridgeHttpClient, webApplicationFactory.Services);
    
    var response = await examplesControllerClient.ReadAgeFromHttpContext(additionalParameters: new QueryOrRouteParameter("age", 10));

    Assert.AreEqual(10, response.Result);
}
```

Ridge offers following predefined parameters:

* `HttpHeader` - Sets header based on the key provided.
* `QueryOrRouteParameter` - Set route or query parameter.
  If key matches any route parameter it is added to route, otherwise it is added to query.
* `BodyParameter` - Sets request body.

Those parameters will be mapped automatically without any custom `HttpRequestFactoryMiddleware`.

## ValueTuple as custom parameter

Ridge offers implicit cast from `ValueTuple` to `CustomParamter` therefore you can write:

```csharp
var response = await examplesControllerClient.ReadAgeFromHttpContext(additionalParameters: ("age", 10));
```

instead of

```csharp
var response = examplesControllerClient.ReadAgeFromHttpContext(additionalParameters: new AdditionalParameter("age", 10));
```