## Setup for controllers

Change all usages of `ActionResult` to `ControllerResult` and mark all public methods in controller as virtual:

```csharp
// Before
public ActionResult<int> Method()
{
   return BadRequest("Error");
}

// After
public virtual ControllerResult<int> Method()
{
   return BadRequest("Error");
}

```
That is all.

## Swagger support

Swagger displays incorect return types for `ControllerResult`. To fix this error add the folowing lines to your startup:

```csharp
public void ConfigureServices(IServiceCollection services)
{
   //...
   services.AddRidge();
   //...
}
```

## Improved exceptions

Asp.net core transforms all exceptions into 500 errors. This is useful in production but not so much in tests.
Ridge alows you to add middleware which allows tests to rethrow exceptions instead of returning 500.

Folowing code shows how to add this middleware:
```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
   if (env.IsDevelopment())
   {
      app.UseDeveloperExceptionPage();
   }
   // add this line after any middleware which handles exceptions
   app.UseRidgeImprovedExceptions();
   
   //..
}
```

Ridge rethrows exceptions with correct callstack. One downside is that exceptions for synchronous methods are wrapped in aggregate exception.

