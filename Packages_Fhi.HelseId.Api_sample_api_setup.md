# Api in web-backend

How to use a api in a web-backend? Register both HelseIdApiAuthentication and HelseIdWebAuthentication (in this order).

```c#
public class Startup
{
  public void ConfigureServices(IServiceCollection services)
  {
    // Register HelseIdApiAuthentication
    services.AddHelseIdApiAuthentication(_helseIdApiConfiguration);

    // Register HelseIdWebAuthentication
    mvcBuilder = services.AddHelseIdWebAuthentication(_helseIdWebConfiguration, ...);
    mvcBuilder.AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    });  
  }
}
```

In the web-controllers (or SignalR-hubs) consumed by end-users that require a logged in user with a security_level claim the default Cookies/HelseID authentication schemes will be used by default.
```c#
[Route("api/[controller]")]
[Authorize]
[ApiController]
public class WebController : Controller // Web-controller
{  
}

[Authorize]
public class SignalRHub : Hub // SignalR-hub
{    
}
```

In the api-controllers consumed by machine-to-machine communication that require a api-scope an explicit Bearer authentication scheme must be specified in the controller for it to be used.
```c#
[ApiController]
[Authorize(AuthenticationSchemes = JwtBearerDefaults.AuthenticationScheme)]
[Route("api/[controller]")]
public class ApiController : Controller // Api-controller
{  
}
```
