# Overview

## Introduction

Fhi.HelseId is set of packages giving full integration to NHN HelseId for authentication and authorization based on OAuth.

Fhi.HelseId can be used for both Web backend, with full front-end support, for a Web Api and for background processes (worker processes) using machine tokens.

See [background information](BackgroundInformation) for more information on how the system works.

## The different primary packages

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



## NHN Selvbetjening for HelseId

See the [documentation](https://selvbetjening.test.nhn.no/docs#helseid) for information

In Selvbetjening you register your clients and APIs.  The clients must also be configured, and you will get a json file with ready-to-go configuration including a generated Jwk keypair.

## Setup and usage

See [Setup WebBackend](SetupWebBackend) for how to set up a Web Backend, with AuthControllers.

See [Setup Webbackend with Blazor](SetupWebBackendBlazor) for how to set up a Web Backend with Blazor.

See [Setup Api](SetupApi) for how to set up a Web Api for incoming requests.

See [Setup API as a client](SetupClientCredentials) for how to set up Machine-to-machine authenticated calls using a client credentials setup. Used with APIs or standalone services to call other APIs.

See [Setup Refit for HelseId](SetupHelseIdRefit) for how to set up authenticated outgoing API calls using [Refit](https://github.com/reactiveui/refit).

See [Setup Refit for ClientCredentials](SetupClientCredentialsRefit) for how to set up authenticated outgoing API calls using [Refit](https://github.com/reactiveui/refit) in a Machine-to-Machine scenario.

## Miscellaneous bits and pieces

### Secret types

See how to use [different secret types](Handling-of-various-secret-types).

Default is set up to use the Jwk key set in the configuration file.

### DPoP

See the what and how of [DPoP](Demonstrating-Proof-of-Posession-(DPoP).

### Swagger logins in development  :star:

You can now have login to HelseId directly in Swagger, using the [Swagger package](https://www.nuget.org/packages/Fhi.HelseId.Swagger).
For details, see [the readme here](https://github.com/FHIDev/fhi.helseid/tree/master/Fhi.HelseId.Swagger)

### Upgrading from pre-version 6

Version 6 introduces new packages to replace the older ones.
If you're upgrading you need to do some changes in your code.

See [Upgrade to version 6.0](https://github.com/FHIDev/fhi.helseid/wiki/Upgrading-from-5.x-of-Fhi.HelseId) for more information.

### Other providers

The packages were originally written for using with Nhn HelseId, but they can also be used with other providers.

Soon to come:  IDPorten.