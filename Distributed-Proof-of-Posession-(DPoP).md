# What is DPoP
DPoP (Distributed Proof of Posession) is an addition to the OAuth specification ([RFC9449](https://datatracker.ietf.org/doc/html/rfc9449)) that mitigates the risk of an attacker obtaining an access token to access your APIs. It is a requirement in the NHN security profile.

# How does it work
Compared with normal Bearer authentication, DPoP has its own authentication scheme (DPoP) in addition to a DPoP-header (the proof) which is sent alongside the HTTP request.

Normally your HTTP request has a Bearer authentication token, like this:

```http
POST https://test-personoppslagapi-grunndata.fhi.no/V2/Person HTTP/1.1
Host: test-personoppslagapi-grunndata.fhi.no
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Ijc4NjY3R...
X-Correlation-ID: 2592156e-7e16-4334-a70e-3a5030329d7b
traceparent: 00-e7e57a193132cd50a00c5a9f0be43dde-af6906de6aa056ba-00
Content-Type: application/json; charset=utf-8
Content-Length: 125

{"fnr":"03742297208","id":null,"key":null,"inclHistory":true,"infoParts":"AllFhi","constructParts":"Alle","inclRawdata":true}
```


With DPoP, the Authentication scheme is changed to `DPoP` and it also introduces a new DPoP header (referred to as the _proof_).

```http
POST https://test-personoppslagapi-grunndata.fhi.no/V2/Person HTTP/1.1
Host: test-personoppslagapi-grunndata.fhi.no
Authorization: DPoP eyJhbGciOiJSUzI1NiIsImtpZCI6Ijc4NjY3Rjk...
DPoP: eyJhbGciOiJQUzI1NiIsInR5cCI6ImRwb3Arand0IiwiandrIjp7I...
X-Correlation-ID: caef1419-a500-476a-a7d6-8537ad9b6570
Transfer-Encoding: chunked
traceparent: 00-5bb15216221eb2798c582326ee049fe7-a442ac060a16b6cc-00
Content-Type: application/json; charset=utf-8
Content-Length: 125

{"fnr":"03742297208","id":null,"key":null,"inclHistory":true,"infoParts":"AllFhi","constructParts":"Alle","inclRawdata":true}
```

## Header

JWT Header:
```json
{
  "alg": "RS256",
  "kid": "78667F90DC11BF04BD9467D1F9120C4A4340B4CF",
  "x5t": "eGZ_kNwRvwS9lGfR-RIMSkNAtM8",
  "typ": "JWT"
}
```
JWT Body:
```json
{
  "iss": "https://helseid-sts.test.nhn.no",
  "nbf": 1727682258,
  "iat": 1727682258,
  "exp": 1727682858,
  "aud": [
    "fhi:grunndata.personoppslagapi",
    "fhi:grunndata.oppslagapi"
  ],
  "cnf": {
    "jkt": "2qFx_g8VE9e2TGrekkhLQ-2W4ChWvEHUtpW7tlRvJk8"
  },
  "scope": [
    "openid",
    "profile",
    "helseid://scopes/identity/pid",
    "helseid://scopes/identity/pid_pseudonym",
    "helseid://scopes/identity/security_level",
    "fhi:grunndata.personoppslagapi/grunndata",
    "fhi:grunndata.oppslagapi/all",
    "offline_access"
  ],
  "amr": [
    "pwd"
  ],
  "client_id": "20cfbb73-4cb2-4b20-b801-e805da5c14d5",
  "client_amr": "private_key_jwt",
  "sub": "PGzVzvP2JvlXV++OJSJAQG5d99BH8QsikmxpdIAKSZk=",
  "auth_time": 1727682257,
  "idp": "testidp-oidc",
  "helseid://claims/identity/pid": "06828399789",
  "helseid://claims/identity/security_level": "4",
  "helseid://claims/identity/pid_pseudonym": "PGzVzvP2JvlXV++OJSJAQG5d99BH8QsikmxpdIAKSZk=",
  "helseid://claims/hpr/hpr_number": "565505933",
  "name": "KVART GREVLING",
  "given_name": "KVART",
  "middle_name": "",
  "family_name": "GREVLING",
  "helseid://claims/client/amr": "rsa_private_key",
  "helseid://claims/client/client_name": "FOLKEHELSEINSTITUTTET - Fhi.Grunndata.OppslagWeb2",
  "sid": "4FDA9139E77464F756C7F17F9490DBC5",
  "jti": "C766AF2D635758C28D1A36ABD109F992"
}
```

Bearer
JWT Header:
```json
{
  "alg": "RS256",
  "kid": "78667F90DC11BF04BD9467D1F9120C4A4340B4CF",
  "x5t": "eGZ_kNwRvwS9lGfR-RIMSkNAtM8",
  "typ": "JWT"
}
```

JWT Body:
```json
{
  "iss": "https://helseid-sts.test.nhn.no",
  "nbf": 1727682759,
  "iat": 1727682759,
  "exp": 1727683359,
  "aud": [
    "fhi:grunndata.personoppslagapi",
    "fhi:grunndata.oppslagapi"
  ],
  "scope": [
    "openid",
    "profile",
    "helseid://scopes/identity/pid",
    "helseid://scopes/identity/pid_pseudonym",
    "helseid://scopes/identity/security_level",
    "fhi:grunndata.personoppslagapi/grunndata",
    "fhi:grunndata.oppslagapi/all",
    "offline_access"
  ],
  "amr": [
    "pwd"
  ],
  "client_id": "20cfbb73-4cb2-4b20-b801-e805da5c14d5",
  "client_amr": "private_key_jwt",
  "sub": "PGzVzvP2JvlXV++OJSJAQG5d99BH8QsikmxpdIAKSZk=",
  "auth_time": 1727682759,
  "idp": "testidp-oidc",
  "helseid://claims/identity/pid": "06828399789",
  "helseid://claims/identity/security_level": "4",
  "helseid://claims/identity/pid_pseudonym": "PGzVzvP2JvlXV++OJSJAQG5d99BH8QsikmxpdIAKSZk=",
  "helseid://claims/hpr/hpr_number": "565505933",
  "name": "KVART GREVLING",
  "given_name": "KVART",
  "middle_name": "",
  "family_name": "GREVLING",
  "helseid://claims/client/amr": "rsa_private_key",
  "helseid://claims/client/client_name": "FOLKEHELSEINSTITUTTET - Fhi.Grunndata.OppslagWeb2",
  "sid": "95A2A60C8666134DF13DB445E0A3BE47",
  "jti": "01C64ECEAE30E1CF639BEC9F5C9B11EF"
}
```

## Proof

```json
{
  "alg": "PS256",
  "typ": "dpop+jwt",
  "jwk": {
    "alg": "PS256",
    "e": "AQAB",
    "kty": "RSA",
    "n": "whMxivhxWOhB3cPnyNU1eLzyRMazE0f9uEZiDtxfoOTbWgVVQcPLtGLhKuNQbc9KAQag4PSke52ftDWm59uajocI0iM3GhKEECc_f2kJSBZJwGsiSR2J_Rc1cjYybKzidIL5WTxT8vn60QvoBAp4E7YsG5lpLP8fQB3FO2F1NwZmtxELzUBkpgreXEjSzuYZ98KbQBDAp-HjyunKDjXRg_ih7W4fm5WQaPNxjjDrpTHcgTMHp4GYfdQE4VcRAA4QNtj5XZJ0FXMWKIJmI5fokBkrGO7FXBuFUS55EgDpZNA8z-r0FrhXxA-vNJ8TRtR5MbjuEn15XDNRVHtigy3boaSpXInnNsuaJVmiKmfJeVNvTEqJazOuI3T97IsVNoVwptTdViy4GVpVLobMdVyeKC5GWGkvOGhWi2_aRlJSO4TJogs6iKUp3wKQFAKdSBZeBG79tT5neX9lL2QkqdPKNKt0IKwpQ-5Tkjtle84ke-dcb7XqER2DxWp_oky8w8MmkfBE1JpL2M_bl7N2W4QFt46q30awqGqdX97j4PbtR1hNB4mIjLYRuls_1xgf-h9gIqrCzyuKdBzWEEpWHpULHf4TDrS9CG2rnPaeoUnoUB4DJS_lqZmeGWz1dCnyKcCaPu4In-2XyW_gUSYP5rA0nhJfgcwIwooiuVaQZ8-WSSE"
  }
}
```

```json
{
  "jti": "206589d4-cc29-46e5-97bd-fe087b6cd5c6",
  "htm": "POST",
  "htu": "https://localhost:5001/V2/Person",
  "iat": 1727682360,
  "ath": "AvuXYAh488H6WHppQ37CRVg3g6ZjL2ys1n6PRZig3wI"
}
```


With DPoP, a client will have a public and private key (from your HelseID configuration) which it uses to sign a JWT. This JWT will also include a timestamp, a unique identified, the URL of the API endpoint, and the HTTP method. 