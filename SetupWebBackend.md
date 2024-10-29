# Setup a Web Backend with Fhi.HelseId.Web

## The most simple setup of the application

Let's assume you only need a web backend with ordinary user login, and no special requirements, that is no apis to be called.  This is the most simple setup.

### Step 1: Add the package

In the csproj file, add the following line in an appropriate itemgroup:

```xml
<PackageReference Include="Fhi.HelseId.Web" Version="6.0.0" />
<PackageReference Include="Fhi.AuthControllers" Version="6.0.0" />
```
Use the latest package version you can find on nuget.org.

### Step 2: Set up the SPA proxy for development

In the csproj file, add the following lines in an appropriate propertygroup:

```xml
    <SpaRoot>..\MyWebApp.Client</SpaRoot>
    <SpaProxyLaunchCommand>npm start</SpaProxyLaunchCommand>
    <SpaProxyServerUrl>https://localhost:4200</SpaProxyServerUrl>
```

The SpaRoot should point to YOUR angular project.

### Step 3: Add the configuration

In the appsettings.json file, add the following configuration:

```json
  "HelseIdWebKonfigurasjon": {
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret from the Jwk section in the selvbetjening config file you received"
  }
```

In the appsettings file for development, add the following line to the `HelseIdWebKonfigurasjon` :

```json
    "DevelopmentRedirectUri": "https://localhost:4200"
```

This will ensure you can start up the frontend from Visual Studio during development.  Note that this is only for development, and should not be present in production.

Client_Id and secret are found in the json file you received from the selvbetjening.

*Note: In production you will use the production STS, and the production client id and secret.*

### Step 4: Add the code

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

## Development considerations

If you follow the standard setup for an angular project, you will have the web-backend code and the frontend code in two separate projects.

In order to make this run locally on your development system, using `angular` as the frontend framework, you need to set up some things:

### Changes to the angular code

#### Add a proxy.conf.js file

Add a file containing the below to src folder in your angular project:

```javascript
const { env } = require('process');

const target = env.ASPNETCORE_HTTPS_PORT ? `https://localhost:${env.ASPNETCORE_HTTPS_PORT}` :
  env.ASPNETCORE_URLS ? env.ASPNETCORE_URLS.split(';')[0] : 'https://localhost:43371';


const PROXY_CONFIG = [
  {
    context: [
      "/api",
      "/Account",
      "signin-callback",
      "signout-callback"
    ],
    target,
    secure: false,
    changeOrigin: true,
    logLevel: "debug"
  }
]

module.exports = PROXY_CONFIG;
```

Change the port number to match the port number you have set in your launchsettings.json file for the backend.

#### Add a redirect interceptor

Add a file called `auth-redirect.interceptor.ts` to the `src/app` folder in your angular project:

```typescript
import { HttpErrorResponse, HttpEvent, HttpEventType, HttpHandler, HttpInterceptor, HttpRequest, HttpResponse, HttpStatusCode } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class AuthRedirectInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(tap({
      error: (err: any) => {
        if (err instanceof HttpErrorResponse) {
          if ((err.status == HttpStatusCode.Unauthorized)) {
            window.location.href = '/Account/Login';
          }
        }
      }
    }));
  }
}
```

#### Add the interceptor to the app.module.ts

It is located under the `src/app` folder.

Ensure the interceptor is added to the providers array in the `app.module.ts` file, in the `@NgModule` decorator:

```typescript
providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthRedirectInterceptor, multi: true }],
```

## Running the application in development

### Ensure launchsettings.json is set up correctly

You should have a profile that looks like this  (under the section `profiles`):

```json
"https": {
  "commandName": "Project",
  "dotnetRunMessages": true,
  "launchBrowser": true,
  "launchUrl": "swagger",
  "applicationUrl": "https://localhost:43371",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "ASPNETCORE_HOSTINGSTARTUPASSEMBLIES": "Microsoft.AspNetCore.SpaProxy"
  }
}
```

Note that the `àpplicationUrl` should be set to a port number of your choosing and should match the port number in the proxy.conf.js file in the angular project.

Ensure this profile is chosen in the dropdown in Visual Studio. It will then be stored as the active profile in the `csproj.user` file.

In VS go to the Configuration manager (either from the context menu in the solution explorer or from the dropdown in the toolbar) and set both the backend and frontend as startup projects, using the Multiple Startup projects options.

## Demo application

You can see a [demo application here](https://github.com/FHIDev/fhi.helseid.demo/tree/main/MyWebApp).

This demo application consist of an Angular frontend and a backend.  There is no external API calls from this demo.

## Add outgoing API calls

**TBD**
