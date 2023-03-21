# Exceptions instead of 500 status code

Let's say we have the following controller:

```csharp
[GenerateClient]
public class ExamplesController : ControllerBase
{
    [HttpGet("ActionWithError")]
    public ActionResult ActionWithError()
    {
        throw new InvalidOperationException("Something went wrong unexpectedly.");
    }
}
```

And test which calls this controller:

```csharp
[Test]
public async Task ThrowExceptionTest()
{
    using var webApplicationFactory = new WebApplicationFactory<Program>().WithRidge();
    var httpClient = webApplicationFactory.CreateClient();
    var examplesControllerClient = new ExamplesControllerClient(httpClient, webApplicationFactory.Services);
    
    var response = await examplesControllerClient.ActionWithError();
    
    Assert.True(response.IsSuccessStatusCode);
}
```

This test will fail with the error 'Expected: True But was: False' and no more information is provided.
This is less than ideal because we don't know what went wrong.

To improve the debugging experience Ridge offers special middleware which can be added to your ASP.NET pipeline.
This middleware saves the exception and then rethrows it in test code. To add this middleware use the following example:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// WasApplicationCalledFromTestClient and ThrowExceptionInsteadOfReturning500 are extension methods from Ridge package
// namespace Ridge.Setup;
if (app.WasApplicationCalledFromTestClient())
{
    app.ThrowExceptionInsteadOfReturning500();
}
app.UseStaticFiles();
app.Run();
```

Previous test now fails with the error `"System.InvalidOperationException: Something went wrong unexpectedly."`
and with correct call stack.
