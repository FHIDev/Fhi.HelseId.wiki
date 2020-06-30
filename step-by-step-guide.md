# Step by step guide to implementation

## Adding the Fhi.HelseId component to your Web Backend

### **Add your own configuration class**

Fhi.HelseId has a built-in abstract configuration class, which contains the required and default settings you need.  You need to create your own configuration class where you might add other settings if you need that.

For dependency injection of this class, it is wise to also add an interface for it.

``` csharp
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

### **Set up ConfigureServices**

