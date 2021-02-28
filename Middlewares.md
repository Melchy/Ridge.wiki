# Ridge middlewares

Ridge uses middlewares to add custom extendability. Ridge uses two kinds of middlewares `PreCallMiddleware` and `CallMiddleware`.

## PreCallMiddleware

This middleware is used to transform request parameters beforet the url is generated.
This is often useful when you need to support custom ModelBinder.

Example:

Lets pretend that we have application which has following controller actions:

```csharp
    [HttpGet("CustomBinder/{countryCode}")]
    public virtual async Task<ControllerResult<string>> CustomBinder([ModelBinder(BinderType = typeof(CountryCodeBinder))]CountryCode countryCodeBinded)
    {
        await Task.CompletedTask;
        return countryCodeBinded.CountryCode;
    }

    public class CountryCodeBinder : IModelBinder
    {
        private readonly CountryCodeService _countryCodeService;

        public CountryCodeBinder(CountryCodeService countryCodeService)
        {
            _countryCodeService = countryCodeService;
        }

        public Task BindModelAsync(ModelBindingContext bindingContext)
        {
            // Take country code from route
            var countryCode = bindingContext.ActionContext.HttpContext.Request.RouteValues["countryCode"].ToString();
            // Bind CountryCode only if valid
            if (_countryCodeService.IsValidCountryCode(countryCode))
            {
                bindingContext.Result = ModelBindingResult.Success(new CountryCode(
                    CountryCode = countryCode,
                    DistanceFromUser = _countryCodeService.GetDistanceFromUser(countryCode)
                    ));
            }
            return Task.CompletedTask;
        }
    }
```

In this example we have controller which takes country code from url and binds it only if it is valid. Binder also adds DistanceFromUser to country code object. Just for clarification - **this example is terrible use of model binders**. But it is useful example.

As you can see ridge can not bind `CountryCode` because it does not define `[FromQueryAttribute]`. Additionaly you can not create `CountryCode` object in tests because it has contructor taking two parameters.

To solve those problems we will use `PreCallMiddleware`.

```csharp
using var webAppFactory = new WebApplicationFactory<Startup>();
var conterollerFactory = new ControllerFactory(webAppFactory.CreateClient(), webAppFactory.Services);
// Use pre call middleware
application.ControllerFactory.AddPreCallMiddleware(new CountryCodePreCallMiddleware());
var testController = application.ControllerFactory.CreateController<TestController>();
var result = await testController.CustomBinder(new TestCountryCode("en"));
result.Result.Should().BeEquivalentTo("en");

public class CountryCodePreCallMiddleware : PreCallMiddleware 
{
    var testCountryCode = invocationInformation.Arguments.FirstOrDefault(x => x is TestCountryCode);
    if (testCountryCode != null)
    {
        invocationInformation.RouteParams["countryCode"] = ((TestCountryCode)testCountryCode).CountryCode;
        await next();
        return;
    }

    // Add check if somebody used the call incorectly
    var countryCode = invocationInformation.Arguments.FirstOrDefault(x => x is CountryCode);
    if (countryCode != null)
    {
        throw new InvalidOperationException($"Use {nameof(TestCountryCode)} instead of {nameof(CountryCode)}");
    }
    await next();
}

public class TestCountryCode : CountryCode
{
    public TestCountryCode(string countryCode) : base(countryCode, 0)
}
```

In this example we added `CountryCodePreCallMiddleware` which sets `countryCode` as one of the `routerParams`. We have also added `TestCountryCode` which changes constructor to use only the argument relevant in the test.

It is also usefull to add check for usage of `CountryCode` instead of `TestCountryCode`.

```csharp
public class CountryCodePreCallMiddleware : PreCallMiddleware 
{
    var testCountryCode = invocationInformation.Arguments.FirstOrDefault(x => x is TestCountryCode);
    if (testCountryCode != null)
    {
        invocationInformation.RouteParams["countryCode"] = ((TestCountryCode)testCountryCode).CountryCode;
        await next();
        return;
    }

    // When somebody uses CountryCode instead of TestCountryCode exception is thrown.
    var countryCode = invocationInformation.Arguments.FirstOrDefault(x => x is CountryCode);
    if (countryCode != null)
    {
        throw new InvalidOperationException($"Use {nameof(TestCountryCode)} instead of {nameof(CountryCode)}");
    }
    await next();
}
```

## CallMiddleware

//TODO