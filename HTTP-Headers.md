HTTP Strict-Transport-Security (HSTS) header:
Ensuring that the website is only accessed over HTTPS.
max-age: This directive specifies the time, in seconds, that the browser should remember that a site is only to be accessed using HTTPS. A secure value for max-age is at least 31536000 seconds (1 year)12.
includeSubDomains: This optional directive ensures that the rule applies to all subdomains of your site. Including this directive is recommended for enhanced security