A CMS has always problems with Hackers who want to damage or overtake the cms.

Therefore a firewall like modsecurity is always recommended. 

Typesettter has a 404-errorpage. The text is editable in the cms. 

The user should always control during login, whether at the loginpage domain.com/Admin or similar a long string is appended. Then is danger for XSS - ownership-hack or similar.

* At [Sucuri - Sitecheck ](https://sitecheck.sucuri.net/) is a free possibility to check the installation.

* A free [SSL-Checker](https://www.sslshopper.com/ssl-checker.html)

***
Some users may get a message that a certificate is unsafe (fopen(): Peer certificate CN=`tp531test.nice-turing.85-214-33-20.plesk.page' did not match expected CN=`www.tp531test.nice-turing.85-214-33-20.plesk.page'
    in: /var/www/vhosts/abc/tp531test/tp531test/include/tool/RemoteGet.php on line: 191 ). In such cases the certificate of the provider is not sufficient

 1.   allow_url_fopen must be enabled: This allows PHP to even try to open a remote URL with fopen(). If this is off, you'll get a different error, or the RemoteGet function will fail silently. 

 2.   The SSL Certificate must be valid: Even with allow_url_fopen enabled, PHP will still perform a security check on the SSL certificate. If the certificate name doesn't match the requested URL (your original CN did not match error), the connection will be blocked.