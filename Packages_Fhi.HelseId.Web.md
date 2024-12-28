# Introduction Fhi.HelseId.Web Package

The HelseId.Web package handles authentication and authorization for incomming requests through ASP .Net Core middleware. It is for Web applications following BFF pattern.The package has middleware for authentication and authorization.

![](images/Packages_Helseidweb_overview.png)

## Authentication
The authentication middleware specifies best practice use of the the NHN HelseId OpenId Connect provider. 

### Authentication schemes

## Authorization
The authorization middleware contains a set of authorization policies that can be configured through the HelseIdWebKonfigurasjon.


### Authorization policies
Policies defines a set of requirements that must be met for access to be granted. Policies define what needs to be checked on the incomming requests before executing the endpoint. 

|Policy                     | Description                                       |
|-------------------------  |---------------------------------------------------|
|Authenticated              | Require authenticated user. Denys requests that does not have authenticated user
|HidOrApi                   | Checks the [security level](https://utviklerportal.nhn.no/informasjonstjenester/helseid/bruksmoenstre-og-eksempelkode/bruk-av-helseid/docs/ teknisk-referanse/claims_nb_nomd/) accepted |
|HprNummer                  | If *RequireHprNumber* is true the HprAuthorizationRequirement checks if the user has an Hpr Number. *Note: IncludeHprNumber must be set to get Hprnumber in id_token*|
|GodkjentHprKategoriPolicy  | If **  |
|NoAuthorization            | This is for development only. *AuthUse* property is set to false will not require authentication and authorization|