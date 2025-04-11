# HTTP Strict-Transport-Security (HSTS) header:
Ensuring that the website is only accessed over HTTPS.
* max-age: This directive specifies the time, in seconds, that the browser should remember that a site is only to be accessed using HTTPS. A secure value for max-age is at least 31536000 seconds (1 year)12.
* includeSubDomains: This optional directive ensures that the rule applies to all subdomains of your site. Including this directive is recommended for enhanced security

# Content-Security-Policy (CSP) header:
Controlling the resources that the browser is allowed to load.

Directives:
default-src 'self';

script-src: Specifies valid sources for JavaScript.
script-src 'self' https://trusted.com;

frame-ancestors: Specifies valid sources that can embed the page. 
frame-ancestors 'none';

'unsafe-inline' 'unsafe-eval' should not be used. Instead use nonce or hash values.

# X-Frame-Options: 
Prevents clickjacking by controlling whether your site can be embedded in frames.

X-Frame-Options: DENY




