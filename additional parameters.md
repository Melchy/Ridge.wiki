# Additional parameters

Every generated caller method contains optional parameter called `AdditionalParameters`. `AdditionalParameters`
can be used in [`HttpRequestFactoryMiddleware`](TODO) to alter request generation.

Additional parameters are most useful when you need to pass some information to
a single request. If you need to alter multiple requests, it is usually better to customize
the [client generation](TODO see here).

## Use of AdditionalParameters

Let's say we have the following endpoint:

```csharp
[HttpGet("ReadAgeFromHttpContext")]
public async Task<string> ReadAgeFromHttpContext()
{
    return HttpContext.Request.Query["age"];
}
```

Ridge doesn't generate any parameter for `age` because action doesn't define any arguments (see more about client
generation [here](TODO). Because of this we need to use `AdditionalParameters`.
Folowing test shows how to use`AdditionalParameters`:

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

To make this test work we also need to add [`HttpRequestFactoryMiddleware`](TODO) which will use `AdditionalParameters`:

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

Ridge offers predefined custom parameters which are automatically mapped to headers,
query parameters, route parameters and body.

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

Ridge offers following predefined additional parameters:

| Parameter type          | Description                               |
|-------------------------|-------------------------------------------|
| `HttpHeader`            | Sets header based on the key provided.    |
| `QueryOrRouteParameter` | Sets query or route parameter to request. |
| `BodyParameter`         | Sets request body.                        |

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

### Special custom parameters

