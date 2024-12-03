# Details on configuration of HelseId

The settings for the HelseId configuration is as described in the json below:

```json
"HelseIdWebKonfigurasjon": {
    "AuthUse": "true",
    "UseHpr": "true",
    "UseHprNumber":  "true",
    "UseHttps": "true",
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret or file name for keypairs",  // See last section below for details and use with keypairs
    "Scopes": [
      "yourorg:your_api/gateway"
    ],
    "SecurityLevels": ["3","4"]
  },
```

When adding this to the appsettings.json file, you don't need to set every field, because they have defaults that you can rely on. So just override what you need, and then set what doesn't have any defaults:

## Defaults

The following fields have default values:

```
   "AuthUse": "true",
   "UseHprNumber":  "true",  // HprNumber is the Hpr number of the user
   "UseHpr": "false",  // Control if you want to use the Hpr register, to check for existence of the user or if it is in a approved Hpr category. Note this needs extra configuration
   "UseHttps": "true",
   "Debug":"false"
```

For development and test use, you could set the AuthUse to false, to make it easier to work with the application. 

Turning AuthUse off (false), will also turn UseHprNumber to false, and then stop any access to the Hpr register.

## Startup values

In addition you have two fields that have a starting value, which you can expand on:

```json
   "Scopes": "",
   "SecurityLevels": ["3","4"]
```

Scopes have a series of startup values which you should not, and cannot change.  These are required for proper use of HelseId.  THeir values can be seen in the [code](https://github.com/folkehelseinstituttet/fhi.helseid/blob/09fc891f2144a89ab570b21500a72dcf8130afa0/Fhi.HelseId/Web/HelseIdWebKonfigurasjon.cs#L64)

The Security levels should not be touched either, but you can replace it to allow only level 4.  That could cause issues with some Health institutions though. 

## Required settings

You need to set values for the following three fields:

```json
    "Authority": "https://helseid-sts.test.nhn.no/",
    "ClientId": "your_client_id",
    "ClientSecret": "your_client_secret",
```

The Authority is the link to the STS, and shown above is the correct setting for Test, which can also be used for development and QA (at NHN).  It should be replaced with https://helseid-sts.nhn.no/ for production.

The ClientId and ClientSecret are given to you as part of the registration in HelseId.  For Test (including Dev and QA) you will be given these values.  For production, NHN will replace these values with the correct values as part of their Octopus deployment.  If you don't host at NHN you need to procure these values too, and add them to during your own deployment.  They should not be stored in source control.

## ClientSecret

This field can have multiple usages e.g. for Keypairs.

See details in the [Handling of various secret types](Handling-of-various-secret-types.md) page.
