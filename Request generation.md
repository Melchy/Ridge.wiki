# Request generation

Ridge generates `HttpRequest` using pipeline composed of `HttpRequestFactoryMiddleware`.
You can add custom `HttpRequestFactoryMiddleware` to alter the request creation process.
As an example we can add middleware which adds header to the request:

```csharp
public class AddEnglishLanguageHeader : HttpRequestFactoryMiddleware
{
    public override Task<HttpRequestMessage> CreateHttpRequest(
        IRequestFactoryContext requestFactoryContext)
    {
        requestFactoryContext.Headers.Add("Accept-Language", "en-US");
        return base.CreateHttpRequest(requestFactoryContext);
    }
}
```

Example usage of `AddHeaderHttpRequestFactoryMiddleware`:

```csharp
[Test]
public async Task HttpRequestFactoryExample()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge(x =>
    {
        x.HttpRequestFactoryMiddlewares.Add(new AddEnglishLanguageHeader());
    });
    var ridgeHttpClient = webApplicationFactory.CreateClient();
    var examplesControllerClient = new ExamplesControllerClient(ridgeHttpClient, webApplicationFactory.Services);

    // endpoint which returns Accept-Language header 
    var response = await examplesControllerClient.ReturnLanguage();
    Assert.AreEqual("en-US", response.Result);
}
```

## Default middlewares and mapping

Ridge adds to the pipeline initial and final middlewares. Initial middleware gathers
information about the request and final middleware generates the http request.
Custom middlewares are added between these middlewares.

### Initial middleware

Initial middlewares gather information about the request and set the properties of `RequestFactoryContext`.
Parameters are mapped by the following heuristic:

* Parameters with attribute `[FromRoute]` are added to `UrlGenerationParameters` dictionary.
* Parameters with attribute `[FromQuery]` are added to `UrlGenerationParameters` dictionary.
* Parameter with attribute `[FromBody]` is added as request body.
* Parameters with attribute `[FromHeader]` are added to request headers.
* Complex parameter without attribute is added as request body.
* Simple parameters without attribute are added to `UrlGenerationParameters` dictionary.

`UrlGenerationParameters` is dictionary which contains route parameters, query parameters and
further information about the request (e.g. area).

### Final middleware

Final middleware generates the http request using information from `RequestFactoryContext`.
`UrlGenerationParameters` are passed to asp.net method `_linkGenerator.GetPathByRouteValues("", routeParams);`.
More information about
this [method](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.linkgenerator).

### Request generation tips

* It is recommended to use `[FromXXX]` parameters to help ridge map parameters correctly.
* If you are not sure if parameters were mapped correctly you can always use logger (//TODO odkaz) and check test
  output.
* If you are not satisfied with how ridge maps parameters you can always add `RequestFactoryContext` and change the
  generation process.
* Ridge can handle attribute routing and standard routing. It does not matter which one you use.
* Ridge can handle areas.

### Special parameters

When ridge generates caller it automatically removes parameters with attribute `[FromServices]` and
parameters with type `CancellationToken`.
