# Authentication scheme

An authentication scheme is a method defined by clients and servers to specify how authentication is supported and implemented in their communication.

It describes the process, rules, and mechanisms for:

- How a server challenges a client to authenticate.
- How a client provides the necessary authentication information.
- How credentials are structured and validated

There exist several authentication schemes, 
[List of schemes](https://www.iana.org/assignments/http-authschemes/http-authschemes.xhtml). In the [Http protocol][rfc9110] a challenge-response authentication schemes mechanism is based on the WWW-Authenticate and Authorization headers. 

Definitions in [mozilla](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication#authentication_schemes) and [rfc9110](https://www.rfc-editor.org/rfc/rfc9110.html#name-http-authentication)

[rfc9110]:https://www.rfc-editor.org/rfc/rfc9110.html#name-http-authentication