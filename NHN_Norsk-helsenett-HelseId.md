# NHN HelseId

Fhi HelseId libraries uses a OpenId Connect provider, HelseId, delivered by [Norsk Helsenett](https://www.nhn.no/) for authentication and authorization.

See information at [Utvilerportal for HelseId](https://utviklerportal.nhn.no/informasjonstjenester/helseid/)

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
