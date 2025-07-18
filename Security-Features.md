A CMS has always problems with Hackers who want to damage or overtake the cms.

Therefore a firewall like modsecurity and plugins like fail2ban are always recommended. 

Typesettter has a 404-errorpage. The text is editable in the cms. 

The user should always control during login, whether at the loginpage domain.com/Admin or similar a long string is appended. Then is danger for XSS - ownership-hack or similar.

* At [Sucuri - Sitecheck ](https://sitecheck.sucuri.net/) is a free possibility to check the installation.

* A free [SSL-Checker](https://www.sslshopper.com/ssl-checker.html)

* A [DMARC check tool](https://mxtoolbox.com/dmarc.aspx)

* [Email](https://github.com/gtbu/Typesetter-5.3-p8/wiki/Php%E2%80%90Mailer#dkim--safety-for-pishing) security [DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) 
 
***
Some users may get a message that a certificate is unsafe (fopen(): Peer certificate CN=`tp531test.abc' did not match expected CN=`www.tp531test.abc.page' in: /var/www/vhosts/abc/tp531test/tp531test/include/tool/RemoteGet.php on line: 191 ). 

 1.   allow_url_fopen must be enabled: This allows PHP to even try to open a remote URL with fopen(). If this is off, you'll get a different error, or the RemoteGet function will fail silently. 

 2.   The SSL Certificate must be valid: Even with allow_url_fopen enabled, PHP will still perform a security check on the SSL certificate. If the certificate name doesn't match the requested URL (your original CN did not match error), the connection will be blocked. (Include www)

***
== Cacert ==

If You get errors of unsafe certification then evtl. a local [cacert.pem](https://curl.se/docs/caextract.html) can help, which has to be renewed periodically.
Some providers allow a userspecific php.ini in /cert.
````
curl.cainfo = /cert/cacert.pem
openssl.cafile = /cert/cacert.pem
````