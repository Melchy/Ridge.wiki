## Setup for controllers

Add filter and middleware to your startup file:

```csharp
public void ConfigureServices(IServiceCollection services)
{
   //...
   services.AddControllers(options => options.Filters.UseRidgeControllerFilter())
   //...
}

public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
   if (env.IsDevelopment())
   {
      app.UseDeveloperExceptionPage();
   }
   // add this line after UseDeveloperExceptionPage
   app.UseRidgeMiddleware();
   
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
