# Request creation

Ridge creates `HttpRequest` using pipeline composed of `HttpRequestFactoryMiddleware`.
We can separate those middlewares in two categories initial and final. Initial middlewares gather
information about the request. Final middleware uses this information and generates HTTP request.

## Initial middlewares

Initial middlewares gathers information about the request and set the properties of `RequestFactoryContext`.
Client parameters are mapped to the request based on information from original action which was used to generate the
client method
Mapping is executed using following rules:

* Parameters with attribute `[FromRoute]` are added to `UrlGenerationParameters` dictionary.
* Parameters with attribute `[FromQuery]` are added to `UrlGenerationParameters` dictionary.
* Parameter with attribute `[FromBody]` is added as request body.
* Parameters with attribute `[FromHeader]` are added to request headers.
* Complex parameter without attribute is added as request body.
* Simple parameters without attribute are added to `UrlGenerationParameters` dictionary.

`UrlGenerationParameters` is dictionary which contains route parameters, query parameters and
further information about the request (e.g. area).

## Final middleware

Final middleware generates HTTP request using information from `RequestFactoryContext`.
`UrlGenerationParameters` are passed to ASP.NET method `_linkGenerator.GetPathByRouteValues("", routeParams);`.
More information about
this [method](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.routing.linkgenerator).

## Custom middlewares

You can add custom `HttpRequestFactoryMiddleware` to alter the request creation process.
Custom middlewares are added between initial and final middlewares in order in which were added.

Following middleware adds header to the request:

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

### IRequestFactoryContext

`IRequestFactoryContext` contains information about the request. This information is used by final middleware to
generate HTTP request.
It contains following properties:

* `CallId` - unique id of the request which is added to header.
* `CalledControllerMethodInfo` - information about the controller method which target of this request.
* `ServiceProvider` - service provider which can be used to resolve services.
* `ParameterProvider` - can be used to gather information about client and controller parameters.
* `Body` - body of the request.
* `RequestHasBody` - true if request has body. There is difference between body with value `null` and no body.
* `Headers` - headers of the request.
* `UrlGenerationParameters` - dictionary which contains route parameters, query parameters and
  further information about the request (e.g. area).
* `HttpMethod` - HTTP method of the request.

All of those parameters are quite self-explanatory one exception is `ParameterProvider` which is quite complex.
`ParameterProvider` contains following properties:

* `GetClientParameters` - returns collection which contains information about client parameters and their values.
  Note that ControllerParameters don't contain any values only various information about the parameters.
* `GetControllerParameters` - returns collection which contains information about controller parameters and their
  values.
  Client parameters contain values passed to client method call and meta information about the parameters.
* `GetActionAndClientParametersLinked` - returns collection which contains information about client and controller
  parameters linked.
  Parameters are linked even if they were transformed using [TODO odkaz na transform attribute].

## Request generation tips

* It is recommended to use `[FromXXX]` parameters to help ridge map parameters correctly.
* If you aren't sure if parameters were mapped correctly you can always use logger (//TODO odkaz) and check test
  output.
* If you aren't satisfied with how ridge maps parameters you can always add `RequestFactoryContext` and change the
  mapping process.
* Ridge can handle attribute routing and standard routing. It doesn't matter which one you use.
* Ridge can handle areas.

## Special parameters

When ridge generates caller it automatically removes parameters with attribute `[FromServices]` and
parameters with type `CancellationToken`.
