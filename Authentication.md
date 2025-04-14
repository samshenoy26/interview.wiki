# LDAP

# JWT
* Header: type of token (JWT) and the signing algorithm used (e.g., HMAC SHA256 or RSA).
{
  "alg": "HS256",
  "typ": "JWT"
}
* Payload: data
* Signature: It's created by taking the encoded header and payload, and signing them using a secret key or a private key, depending on the algorithm specified in the header.

* Token Tampering: Attackers can modify the payload of a JWT to change the claims. If the signature verification is weak or bypassed, this can lead to unauthorized access12.
* Signature Bypass: If the algorithm specified in the JWT header is changed to "none," the server might accept the token without verifying the signature, allowing attackers to forge tokens12.
* Algorithm Confusion: Attackers can exploit weaknesses in the algorithm used for signing the JWT. For example, if the server supports multiple algorithms, an attacker might switch the algorithm to one that is easier to crack12.
* Replay Attacks: Attackers can capture a valid JWT and reuse it to gain unauthorized access. This is particularly problematic if the token does not have a short expiration time12.
* Expiration Exploits: If the expiration time of a JWT is not properly handled, attackers can use expired tokens to gain access

# SAML

# OAuth
* Resource Owner: User.
* Client: The application requesting access to the resources.
* Authorization Server: The server that authenticates the user and issues access tokens.
* Resource Server: The server hosting the protected resources, which validates the access tokens and provides access to the resources

Authorization Request: The client requests authorization from the resource owner.
Authorization Grant: The resource owner grants authorization, typically through a consent screen.
Access Token Request: The client exchanges the authorization grant for an access token from the authorization server.
Access Token: The authorization server issues an access token to the client.
Resource Access: The client uses the access token to access the protected resources on the resource server

# Cookie:

* Secure: A flag that ensures the cookie is only sent over HTTPS.
* HttpOnly: A flag that prevents the cookie from being accessed through JavaScript, enhancing security.

* SameSite: when cookies are sent with cross-site requests.
* * Strict: The cookie is only sent in a first-party context, meaning it won't be sent with requests initiated from other sites. This provides strong CSRF protection but can be too restrictive for some use cases.
* * Lax: The cookie is sent with top-level navigations and same-site requests, but not with cross-site subrequests (like loading images). This strikes a balance between security and usability12.
* * None: The cookie is sent with all requests, including cross-site requests. However, cookies with SameSite=None must also be marked as Secure, meaning they should only be sent over HTTPS.


# Test Cases

## SAML	
* SAML External Entity Injection and Expansion
* 	SAML Signature Validation
* 	XML Signature Wrapping Vulnerabilities in SAML Endpoint
* 	SAML - Certificate Validity
* 	SAML - Unsigned Logout Request
* 	Excessive SAML Assertion Validity Duration
## JWT	
* JWT/Generic Token discloses Sensitive Information
* 	Resource Server Does Not Validate JWT
* 	Resource Server Accepts the None Algorithm for JWT
* 	JWT Token Key Confusion
* 	Expired & Revoked JWTs Not Rejected
## Oauth 2.0	
* OAuth 2.0 Client Secret Hard-Coded at Client
* 	Insecure Storage of OAuth Access And Refresh Tokens at Client
* 	Overly Broad OAuth 2.0 Token Scope
* 	OAuth 2.0 Redirect URI Not Validated
* 	OAuth 2.0 Access Tokens Have an Overly Long Expiration Time
* 	Weak Handle-Based OAuth 2.0 Access Tokens
* 	OAuth 2.0 Authorization Code Can Be Used More Than Once
* 	Weak OAuth 2.0 Authorization Code
* 	OAuth 2.0 Authorization Code Not Bound To Client
* 	Missing or Insufficient Rate Limiting
## WebSockets	
* TLS/SSL is not enabled on WebSocket endpoint
* 	TLS/SSL is not enforced on WebSocket endpoint
* 	Cross Site Web Socket Hijacking (No Origin header validation)



































































































































