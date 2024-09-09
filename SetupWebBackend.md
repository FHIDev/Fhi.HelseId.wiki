# Setup a Web Backend with Fhi.HelseId

## Most simple setup of the application

Let's assume you only need a web backend with ordinary user login, and no special requirements.  This is the most simple setup.

### Step 1: Add the package

In the csproj file, add the following line in an appropriate itemgroup:

```xml
<PackageReference Include="Fhi.HelseId.Web" Version="6.0.0" />
```

Use the latest package version you can find on nuget.org.

### Step 2: Add the configuration

In the appsettings.json file, add the following configuration:

```json
  "HelseIdWebKonfigurasjon": {
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret from the Jwk section in the selvbetjening config file you received",
  }
```

Client_Id and secret are found in the json file you received from the selvbetjening.

*Note: In production you will use the production STS, and the production client id and secret.*

### Step 3: Add the code

In your `program.cs` file, add the following code in the section for the `builder` near the top:

```csharp
var authBuilder = builder.AddHelseIdWebAuthentication()
    .UseJwkKeySecretHandler()
    .Build()
```

Then just after the `app.UseEndpoints` add the following:

```csharp
app.UseHelseIdProtectedPaths();
```

### Check that you have enabled the authentication and authorization

Just before the `app.UseEndpoints` check that you have a section like:

```csharp
if (authBuilder.HelseIdWebKonfigurasjon?.AuthUse ?? false)
{
    app.UseAuthentication();
    app.UseAuthorization();
}
```

## Creating the client in Selvbetjening

You must register your application in the NHN Selvbetjening.  This is done at [https://selvbetjening.test.nhn.no/](https://selvbetjening.test.nhn.no/).

### Registering the client

1. Select "Nytt Klientsystem" in the menu
1. Page 1:  Add a name following the [Fhi namingstandard](https://fhi.visualstudio.com/Fhi.Felles/_wiki/wikis/Fhi.Guidelines.Wiki/4891/Navngiving) (or your own if you're outside Fhi)
1. "Kjører applikasjonen i nettleseren" : Should be "Ja" normally
1. "Multitenant"  No
1. Page 2: For the test system, select No to standard, and select only Test IDP"
1. Select the sets of scopes you want.  Select at least Navn, Personidentifikator, Pseudonymisert, Sikkerhetsnivå and if relevant HPR number.
1. Page 3: Yes to all klients using the same addresses. Then add a series of relevant redirect Uris. One you need for development is `https://localhost:44300/signin-callback` and `https://localhost:44300/signout-callback`.  Note that the port number should match your development port set in your launchsettings file.  The suffixes `signin-callback` and `signout-callback` has to be there for all redirect uris, as they are the default paths for the Fhi.HelseId component.
1. Page 4: Access token lifetime:  600 secs (!)
1. Use of refresh tokens:  If you are going to call another API from this client, and use the access token provided with the client, then you need to select Yes.  If you are only going to use the access token for the client itself, then No.

### Create a configuration for the client

1. Go to "Ta i bruk HelseId"
1. Select "Ny konfigurasjon"
1. Page 1 : Select your klient
1. Page 2: Accept defaults, which means you will have keypair generated for you.

When done, you can download your config file.

You will get a long key in a text message, which you use to decrypt the config file, and extract the json configuration.

Copy the relevant fields into the appsettings.json file as described above.
