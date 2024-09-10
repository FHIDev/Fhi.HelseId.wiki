# Overview

## Introduction

Fhi.HelseId is set of packages giving full integration to NHN HelseId for authentication and authorization.

Fhi.HelseId can be used for both Web backend, with full front-end support, for a Web Api and for background processes (worker processes) using machine tokens.

## Changes in version 6.0

### Upgrading

Version 6 introduces new packages to replace the older ones.
If you're upgrading you need to do some changes in your code.

See [Upgrade to version 6.0](UpgradeToVersion6) for more information.

### Swagger logins in development  :star:

You can now have login to HelseId directly in Swagger, using the [Swagger package](https://www.nuget.org/packages/Fhi.HelseId.Swagger).
For details, see [the readme here](https://github.com/FHIDev/fhi.helseid/tree/master/Fhi.HelseId.Swagger)

## The different primary packages

There are currently four main packages:

* Fhi.HelseId.Web
* Fhi.HelseId.Api
* Fhi.HelseId.Blazor
* Fhi.ClientCredentials

and one package for the controllers for login, logout, and error handling:

* Fhi.AuthControllers

|Package|Purpose|Version|Comment|
|---|---|---|---|
|[Fhi.HelseId.Web](https://www.nuget.org/packages/Fhi.HelseId.Web)|For Web backends|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Web">|Full front-end support, Angular, React|
|[Fhi.AuthControllers](https://www.nuget.org/packages/Fhi.HelseId.AuthControllers)|For Web backends|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.AuthControllers">|Controllers for login, logout, and error handling|
|[Fhi.HelseId.Blazor](https://www.nuget.org/packages/Fhi.HelseId.Blazor)|For Blazor|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Blazor">|Full support for Blazor in Server mode.  WASM is not supported by HelseId|
|[Fhi.HelseId.Api](https://www.nuget.org/packages/Fhi.HelseId.Api)|For Web APIs|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.HelseId.Api">|Incoming Api handling of access tokens|
|[Fhi.ClientCredentials](https://www.nuget.org/packages/Fhi.ClientCredentialsKeypairs)|For API's who calls other Api's, backgroundprocesses, and similar|<img alt="NuGet Version" src="https://img.shields.io/nuget/v/Fhi.ClientCredentialsKeypairs">|Machine-to-machine tokens|

## NHN Selvbetjening for HelseId

See the [documentation](https://selvbetjening.test.nhn.no/docs#helseid) for information

In Selvbetjening you register your clients and APIs.  The clients must also be configured, and you will get a json file with ready-to-go configuration including a generated Jwk keypair.

## Setup

See [Setup WebBackend](SetupWebBackend) for how to set up a Web Backend, with AuthControllers.

See [Setup Webbackend with Blazor](SetupWebBackendBlazor) for how to set up a Web Backend with Blazor.

See [Setup Api](SetupApi) for how to set up a Web Api for incoming requests.

See [Setup API as a client](SetupClientCredentials) for how to set up a client credentials setup for use in APIs or standalone services to call other APIs.

