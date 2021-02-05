## Setup for controllers

Add filter and middleware to your startup file:

```csharp
public void ConfigureServices(IServiceCollection services)
{
   //...
   services.AddRidge();
   //...
}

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

Change all usages of ActionResult to ControllerResult and mark all methods in controller as virtual:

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
