# Step by step guide to implementation

## Adding the Fhi.HelseId component to your Web Backend

### **Add your own configuration class**

Fhi.HelseId has a built-in abstract configuration class, which contains the required and default settings you need.  You need to create your own configuration class where you might add other settings if you need that.

For dependency injection of this class, it is wise to also add an interface for it.

``` csharp
using Fhi.HelseId.Web;

 public interface IMyHelseIdkonfigurasjon : IHelseIdWebKonfigurasjon
    {

    }

  public class MyHelseIdkonfigurasjon : HelseIdWebKonfigurasjon,  IMyHelseIdkonfigurasjon
    {

    }   

```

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

### **Set up the appsettings.json configuration file**

```json
 "HprKonfigurasjon": {
    "Url": "https://register.test.nhn.no/v2/HPR",
    "Brukernavn": "your_hpr_login",
    "Passord": "your_hpr_password"
  },
  "MyHelseIdkonfigurasjon": {
    "AuthUse": "true",
    "UseHprNumber":  "true",
    "UseHttps": "true",
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret",
    "Scopes": [
      "yourorg:your_api/gateway"
    ],
    "SecurityLevels": ["3","4"]
  },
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

The MyHelseIdkonfigurasjon can be expanded with e.g. more scopes. There are a set of [built-in required scopes](https://github.com/folkehelseinstituttet/fhi.helseid/blob/7e67dc39b942d294d407907b323544789a4eec50/Fhi.HelseId/Web/HelseIdWebKonfigurasjon.cs#L64), and you can add more.   

[Details of the HelseIdkonfigurasjon](helseidkonfigurasjon)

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