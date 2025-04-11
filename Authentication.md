# JWThttps://github.com/samshenoy26/interview/wiki/_new

# SAML

# OAuth

# Cookie:

* Secure: A flag that ensures the cookie is only sent over HTTPS.
* HttpOnly: A flag that prevents the cookie from being accessed through JavaScript, enhancing security.

* SameSite: when cookies are sent with cross-site requests.
> Strict: The cookie is only sent in a first-party context, meaning it won't be sent with requests initiated from other sites. This provides strong CSRF protection but can be too restrictive for some use cases12.
> Lax: The cookie is sent with top-level navigations and same-site requests, but not with cross-site subrequests (like loading images). This strikes a balance between security and usability12.
> None: The cookie is sent with all requests, including cross-site requests. However, cookies with SameSite=None must also be marked as Secure, meaning they should only be sent over HTTPS3.