HelseID supports the following types of secrets: 
* Shared Secret (password)
* Json Web Key
* RSA Key in XML Format
* Enterprise Certificates

The default secret type in Fhi.HelseId is a Shared Secret. To use this you just register the secret in the ClientSecret setting.

## Using other secret types
HelseID recommends using other secret types than Shared Secret and requires this for applications handling sensitive data.

### Json Web Key (JWK)
To use a JWK as a secret you must first generate a key pair. The key pair consists of a private key that your application needs and a public key that is registered as a secret in HelseID. You should never share the private key with anyone, but the public key can be shared freely. 
When the public key is registered in HelseID you must do the following changes in your application: 

1. Change your Startup.cs file and add a secret handler of the `HelseIdJwkSecretHandler` type:

`services.AddHelseIdWebAuthentication(_demoHelseIdConfiguration, _redirectPagesConfiguration, _hprConfiguration, _whitelist, new HelseIdJwkSecretHandler());`

2. Save the JWK as a text file and make sure it is readable by your server. In development you can add this as project content that is copied alongside other resources. In production you want to store this in a file that is only readable by your web hosting process and probably separate from the web application.

3. Change your appsettings.json and let the ClientSecret be the file name of the JWK file.
For instance: `"ClientSecret": "C:\\temp\\fhi.demoapp.secret.json"`

### Json Web Key (JWK) from Selvbetjening config files

If you are using the Nhn HelseId Selvbetjening, and generates a key file, you can use this secrethandler to read the key from that file.

1. Change your Startup.cs file and add a secret handler of the `HelseIdSelvbetjeningSecretHandler` type: `services.AddHelseIdWebAuthentication(_demoHelseIdConfiguration, _redirectPagesConfiguration, _hprConfiguration, _whitelist, new HelseIdSelvbetjeningSecretHandler());`

2. Place the config file in a a known folder, root works fine, and set the ClientSecret to the name of the file.

### RSA Key in XML Format
These secrets are handled the same way as JWK's, but the text file contains the signing key as xml instead of json. Use the HelseIdRsaXmlSecretHandler type instead of the `HelseIdJwkSecretHandler`. 

### Enterprise Certificates
Using an enterprise certificate as a secret imposes some requirements on your application. First you need a valid (test) enterprise certificate. These are issued by Buypass or Commfides. It is possible that your organization already have certificates that you can use. Second, the enterprise certificate must be stored in the Certificate Store on the computer that runs the application. Make sure the process that runs the application can access the private key of the certificate. Third, the organization id from the certificate must be registered as a secret in HelseID. This is an advantage of using enterprise certificates, since your organization id is a static value you don't have to update the secret in HelseID each time you replace your certificate. 

The secret for an enterprise certificate is split in two parts. The first is the name of the Cerfificate Store where the certificate can be found. We support either CurrentUser or LocalMachine. The second part is the thumbprint of your certificate. Separate the two values with a : to get the complete secret string. This will look like the following:
`"ClientSecret": "CurrentUser:31c3bdf2dd61127ee7b58f669d597b19a0d904b6"`

Finally you must register that the application uses the HelseIdEnterpriseCertificateSecretHandler to handle secrets:

`services.AddHelseIdWebAuthentication(_demoHelseIdConfiguration, _redirectPagesConfiguration, _hprConfiguration, _whitelist, new HelseIdEnterpriseCertificateSecretHandler());`

### Shared Secret
If you don't specify a secret handler we default to the `HelseIdSharedSecretHandler`.

### Custom secret types
If you have specific needs for handling secrets that are not supported by the above you can implement the `IHelseIdSecretHandler `on your own. The interface exposes one method: `void AddSecretConfiguration(IHelseIdWebKonfigurasjon configAuth, OpenIdConnectOptions options)` that you must implement.
