# Overview of packages

There are currently four main packages:

* Fhi.HelseId.Web         - For Web Backends using the BFF Pattern
* Fhi.HelseId.Api         - For receiving authenticated Api calls in an API component
* Fhi.HelseId.Blazor      - For Web backends with Blazor using the BFF Pattern
* Fhi.ClientCredentials   - For Machine-to-machine tokens using Client Credentials token flow.

and one package for the controllers for login, logout, and error handling:

* Fhi.AuthControllers

and two [Refit](https://github.com/reactiveui/refit) packages for outbound API calls:

|Package|Purpose|Version|Comment|
|---|---|---|---|
|[Fhi.HelseId.Web](https://www.nuget.org/packages/Fhi.HelseId.Web)|For Web backends|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Web">|Full front-end support, Angular, React|
|[Fhi.AuthControllers](https://www.nuget.org/packages/Fhi.HelseId.AuthControllers)|For Web backends|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.AuthControllers">|Controllers for login, logout, and error handling|
|[Fhi.HelseId.Blazor](https://www.nuget.org/packages/Fhi.HelseId.Blazor)|For Blazor|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Blazor">|Full support for Blazor in Server mode.  WASM is not supported by HelseId|
|[Fhi.HelseId.Api](https://www.nuget.org/packages/Fhi.HelseId.Api)|For Web APIs|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Api">|Incoming Api handling of access tokens|
|[Fhi.ClientCredentials](https://www.nuget.org/packages/Fhi.ClientCredentialsKeypairs)|For API's who calls other Api's, backgroundprocesses, and similar|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.ClientCredentialsKeypairs">|Machine-to-machine tokens|
|[Fhi.HelseId.Refit](https://www.nuget.org/packages/Fhi.HelseId.Refit)|For outgoing API calls when using Fhi.HelseId.Web|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Refit">||
|[Fhi.ClientCredentials.Refit](https://www.nuget.org/packages/Fhi.ClientCredentials.Refit)|For outgoing API calls when using Fhi.ClientCredentials|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.ClientCredentials.Refit">||
