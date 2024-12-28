# Configuration of HelseId


|Property         | Description                         |Value | Required|
|-----------------|-------------------------------------|--------------|----------------|
|AuthUse          |For development and test use, you could set the AuthUse to false, to make it easier to work with the application. Turning AuthUse off (false), will also turn UseHprNumber to false, and then stop any access to the Hpr register.|false/true (default is false)| No|
|Authority        |The Authority is the link to HelseId Oidc Provider. |Use https://helseid-sts.nhn.no/ for production and https://helseid-sts.test.nhn.no/ for test|Yes|
|ClientId         |The ClientId and ClientSecret are given to you as part of the registration in HelseId.  For Test (including Dev and QA) you will be given these values.  For production, NHN will replace these values with the correct values as part of their Octopus deployment.  If you don't host at NHN you need to procure these values too, and add them to during your own deployment.  They should not be stored in source control.||Yes|
|ClientSecret|This field can have multiple usages e.g. for Keypairs.See details in the [Handling of various secret types](Handling-of-various-secret-types.md) page.||Yes|
|Scopes |Add additional scopes to the default values. Default values cannot change. |Their values can be seen in the [code](https://github.com/folkehelseinstituttet/fhi.helseid/blob/09fc891f2144a89ab570b21500a72dcf8130afa0/Fhi.HelseId/Web/HelseIdWebKonfigurasjon.cs#L64)||No|
|SecurityLevels|The level of security that the user was logged in with. The Security levels should not be changed, but you can replace it to allow only level 4.  That could cause issues with some Health institutions though. |["3","4"] possible values is 2,3 and 4|Yes|
|IncludeHprNumber |The *helseid://scopes/hpr/hpr_number* scope will be added. |false/true (default is false)|No|
|RequireHprNumber |Will require that the user has an Hpr number |false/true (default is false)|No|


## Sample
The settings for the HelseId configuration is as described in the json below:

```json
"HelseIdWebKonfigurasjon": {
    "AuthUse": "true",
    "IncludeHprNumber":  "true",
    "RequireHprNumber": "true",
    "UseHttps": "true",
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret or file name for keypairs",  
    "Scopes": [
      "yourorg:your_api/gateway"
    ],
    "SecurityLevels": ["3","4"]
  },
```

When adding this to the appsettings.json file, you don't need to set every field, because they have defaults that you can rely on. So just override what you need, and then set what doesn't have any defaults:

