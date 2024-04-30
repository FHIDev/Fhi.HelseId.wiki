# Step by step guide to implementation



## Set up the appsettings.json configuration file

A minimal configuration file is shown below. The settings for the HelseId configuration is as described in the json below:

```json

  "HelseIdWebKonfigurasjon": {
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret or file name for keypairs",
    "Scopes": [
      "yourorg:your_system.api/all"
    ],
   }

```

This configuration utilizes default values for the other settings. You can add these to the configuration file if you want to override the default values.

PS: If you don't call any Api's just remove the whole Scopes block.

## Adding the Fhi.HelseId component to your Web Backend

The Fhi.HelseId component is a NuGet package that you can add to your project. The package is available on [NuGet.org](https://www.nuget.org/packages/Fhi.HelseId/).

You can add the following line to your csproj file:

```xml
<PackageReference <PackageReference Include="Fhi.HelseId" Version="5.0.0" />/>  // Note, check for the latest version on NuGet.org
```

In the Program.cs (or Startup.cs if older):

Add the following under the section where services are defined:

```csharp
var authBuilder = new HelseIdWebAuthBuilder(builder.Configuration, builder.Services);
authBuilder.AddHelseIdWebAuthentication();
```

Then add the following under the section where the app is configured:

```csharp
authBuilder.UseAuth(app).UseHelseIdProtectedPaths();
```
---------

## TL;RD  - Under construction

    "RedirectPagesKonfigurasjon": {
    "Forbidden": "/Forbidden.html",
    "LoggedOut": "/loggedout.html",
    "Error": "/Error.html",
    "Statuscode": "/Statuscode.html"
  },
  "Whitelistkonfigurasjon": {
    "Whitelist": [
      {
        "PidPseudonym": "QoRoAZVcDB+g7BogVEekz5OpBEHw9k/JvJfBzoaG+iY=",
        "Name": "ANDREAS RUGLAND fnr 21051668852"
      }
    ]
  }

```

The HelseIdWebKonfigurasjon can be expanded with e.g. more scopes. There are a set of [built-in required scopes](https://github.com/folkehelseinstituttet/fhi.helseid/blob/7e67dc39b942d294d407907b323544789a4eec50/Fhi.HelseId/Web/HelseIdWebKonfigurasjon.cs#L64), and you can add more.   

[Details of the HelseIdkonfigurasjon](helseidkonfigurasjon)





### **Add Hpr categories to be on approved list**

If you want to add Hpr approvals, add the list as shown below. Notice that there is no default, so without the list you should turn off this policy.

``` csharp
public sealed class MyApprovals : GodkjenteHprKategoriListe
    {
        public MyApprovals()
        {
            Add(Kodekonstanter.OId9060Lege);
            Add(Kodekonstanter.OId9060Sykepleier);
            Add(Kodekonstanter.OId9060Helsesykepleier);
            Add(Kodekonstanter.OId9060Jordmor);
        }
    }

```
The static class Kodekonstanter contains symbols for all possible categories in the Hpr register.

Note:  Do not choose the ones that end in `Beskrivelse`. 



### **Adding configuration class for the allowed list**


``` csharp
public class Whitelistkonfigurasjon
    {
        public Whitelist Whitelist { get; set; } = new Whitelist();

        public IEnumerable<White> Liste => Whitelist;
    }

```


### **Get the configurations in the Startup constructor**

``` csharp
    private readonly IConfigurationSection helseIdkonfigurasjonSeksjon;
    private readonly IConfigurationSection redirectPagesKonfigurasjonSeksjon;
    private readonly IConfigurationSection hprKonfigurasjonSeksjon;
    private readonly Whitelist whitelist;

    private readonly MyHelseIdkonfigurasjon helseIdKonfigurasjon;


 public StartupWebApi(IConfiguration configuration)
    {
       helseIdkonfigurasjonSeksjon = Configuration.GetSection(nameof(MyHelseIdkonfigurasjon));
            helseIdKonfigurasjon = helseIdkonfigurasjonSeksjon.Get<MyHelseIdkonfigurasjon>(); 

        redirectPagesKonfigurasjonSeksjon = Configuration.GetSection(nameof(RedirectPagesKonfigurasjon));

        hprKonfigurasjonSeksjon = Configuration.GetSection(nameof(HprKonfigurasjon));

        whitelist = Configuration.GetSection(nameof(Whitelistkonfigurasjon)).Get<Whitelistkonfigurasjon>().Whitelist;
    }


```

### **Set up ConfigureServices method for Web Backend** 

In the examples below, we have mapped the configuration settings for UseAuth and UseHttps into corresponding class properties. 

```csharp
public void ConfigureServices(IServiceCollection services)
    {
        ......
        services.AddHttpContextAccessor();
        .....
        services.Configure<MyHelseIdkonfigurasjon>(helseIdkonfigurasjonSeksjon);
        services.Configure<RedirectPagesKonfigurasjon>(redirectPagesKonfigurasjonSeksjon);
        services.Configure<HprKonfigurasjon>(hprKonfigurasjonSeksjon);
        .......
        services.AddSingleton<IWhitelist>(whitelist);
        services.AddScoped<IGodkjenteHprKategoriListe, MyGodkjenninger>();
        .......
        if (UseAuth)
            {
                var result = services.AddHelseIdWebAuthentication(helseIdKonfigurasjon, redirectPagesKonfigurasjon, hprKonfigurasjon, whitelist);
                Log.Verbose("Startup: Policy: {PolicyName}", result.PolicyName);
            }
            else
            {
                Log.Verbose("Startup: Auth avskrudd");
                services.AddControllers();
            }
    }

```

### **Set up Configure method for Web Backend**

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            app.UseCors(builder => builder
                .AllowAnyOrigin()
                .AllowAnyHeader()
                .AllowAnyMethod()
            );

            if (env.IsDevelopment())
            ......

            app.UseRouting();
            if (UseAuth)
            {
                app.UseAuthentication();
                app.UseAuthorization();
            }
            ......
            app.UseEndpoints(endpoints => { endpoints.MapControllers(); });
            ......
            app.UseHelseIdProtectedPaths(helseIdKonfigurasjon,   redirectPagesKonfigurasjon,
                new List<PathString> { StaticFile.AssetsFavicon, StaticFile.StaticCss });

            app.UseFileServer();
            
            if (UseAuth && helseIdKonfigurasjon.UseHttps)
                app.UseHttpsRedirection();

```


## Adding the Fhi.HelseId component to your Web API

### **Add your own configuration class**

```csharp
using Fhi.HelseId.Api;

public class MyAPIHelseIdkonfigurasjon : HelseIdApiKonfigurasjon
    {
        
    }
```
Then load the config section in the Startup class constructor same way as with the Web backend. We call this `configAuth` coming from `configAuthSection`, bot private fields in the class.

### **Set up ConfigureServices method for Web API** 

```csharp
 public void ConfigureServices(IServiceCollection services)
        {
            services.ConfigureHelseIdApiAuthentication(configAuth, configAuthSection);
            
            ConfigureHttpClient(services);
           
            services.AddOptions();
            
            services.Configure<MyAPIHelseIdkonfigurasjon>(Configuration.GetSection(nameof(MyAPIHelseIdkonfigurasjon)));
            
            if (UseAuth)
                services.SetupHelseIdAuthorizationControllers(configAuth);
            else 
                services.AddControllers();
        }
```

### **Set up Configure method for Web Backend**

```csharp
 public void Configure(IApplicationBuilder app, IWebHostEnvironment env, IServiceProvider provider)
        {
            ValidateOptions(provider);

            if (env.IsDevelopment())
            ......
            
            if (UseAuth && UseHttps)
                app.UseHttpsRedirection();
            
            app.UseRouting();

            if (UseAuth)
                app.UseAuthentication();
            
            app.UseAuthorization();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
            });
        }

```

### Set up for use in a  webfarm

See [details for this kind of setup](webfarmsetup)


### Calling anonymous endpoints when using AuthHeaderHandler

You may at some point wish to call anonymous endpoints with a HttpClient that is using AuthHeaderHandler. You can accomplish this by passing a specific Option to the HttpRequestMessage. If an Option named "Anonymous" is added the handler will not try to retrieve an access token:
```cs
var request = new HttpRequestMessage(HttpMethod.Get, "https://mysite/info");
request.Options.TryAdd("Anonymous", "");
client.SendAsync(request);
```