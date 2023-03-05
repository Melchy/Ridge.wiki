## Custom parameters

Every generated caller method contains optional parameter called `CustomParameters`. Custom parameters can be
used to pass additional parameters to `HttpRequestFactoryMiddleware`.

For example if you need to add header to your request you can use the following:

```csharp
[Test]
public async Task CustomParameter()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>()
       .AddHttpRequestFactoryMiddleware(new AddHeaderFromCustomParameters());
    
    var ridgeHttpClient = webApplicationFactory.CreateRidgeClient();
    var examplesControllerCaller = new ExamplesControllerCaller(ridgeHttpClient);

    // action returns all passed headers
    var response = await examplesControllerCaller.CallReturnAllHeaders(customParameters: new CustomParameter("exampleHeader", "exampleHeaderValue"));

    Assert.AreEqual("exampleHeaderValue", response.Result.First(x => x.key == "exampleHeader").value);
}

public class AddHeaderFromCustomParameters : HttpRequestFactoryMiddleware
{
    public override Task<HttpRequestMessage> CreateHttpRequest(
        IRequestFactoryContext requestFactoryContext)
    {
        var customParameters = requestFactoryContext.ParameterProvider.GetCustomParameters();

        foreach (var customParameter in customParameters)
        {
            requestFactoryContext.Headers.Add(customParameter.Name, customParameter.Value?.ToString());
        }
        
        return base.CreateHttpRequest(requestFactoryContext);
    }
}
```

### ValueTuple as custom parameter

Ridge offer implicit cast from `ValueTuple` to `CustomParamter` therefore you can write:

```csharp
var response = await examplesControllerCaller.CallReturnAllHeaders(customParameters: ("exampleHeader", "exampleHeaderValue"));
```

instead of

```csharp
var response = await examplesControllerCaller.CallReturnAllHeaders(customParameters: new CustomParameter("exampleHeader", "exampleHeaderValue"));
```

### Special custom parameters

Ridge offers special custom parameters which are automatically mapped to headers, query parameters, route parameters and
body.

Example:

```csharp
var response = await examplesControllerCaller.CallExample(customParameters: 
new HttpHeader("exampleHeader", "exampleHeaderValue"),
new QueryOrRouteParameter("exampleQueryOrRouteParameter", "exampleQueryOrRouteParameter"),
new BodyParameter("exampleBodyValue"),
);
```

Those parameters will be mapped automatically without any custom `HttpRequestFactoryMiddleware`.