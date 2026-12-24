A CMS has always problems with Hackers who want to damage or overtake the cms. Typesettercms uses php htmlspecialcharacters and a nonce.  The login is optionally encrypted and after repeated incorrect password the login is blocked for 15 minutes.
<br>However, unreliable users may try lo load external code and against some XSS methods only a WAF with filters helps.

[CSP - rules](https://github.com/gtbu/Typesetter5.2/wiki/Security-Features#csp) and [HSTS](https://github.com/gtbu/Typesetter5.2/wiki/Security-Features#hsts) protect against XSS together with a WAF.

**Server-Plugins** like **fail2ban** and its jails (or [crowdsec](https://github.com/crowdsecurity/crowdsec) ) / [Doku](https://doc.crowdsec.net/docs/next/appsec/intro) are always recommended - because over 90% of webtraffic are bots and crawlers.

A local WAF like [modsecurity](https://github.com/owasp-modsecurity/ModSecurity) and [Safeline](https://github.com/gtbu/SafeLine25) or [shieldon](https://github.com/terrylinooo/shieldon) watches and protects the traffic.

Typesettter has a 404-errorpage. The text is editable in the cms. 

The user should always control during login, whether at the loginpage domain.com/Admin or similar a long string is appended. Then is small danger for XSS - ownership-hack or similar.

* At [Sucuri - Sitecheck ](https://sitecheck.sucuri.net/) is a free possibility to check the installation.

* A free [SSL-Checker](https://www.sslshopper.com/ssl-checker.html)

* A [DMARC check tool](https://mxtoolbox.com/dmarc.aspx)

* [CSP Check](https://securityheaders.com/) 

* [Check HTTP Strict Transport Security/HSTS](https://hstspreload.org/?referrer=wordpress.com)

* [Check HSTS test website](https://gf.dev/hsts-test)

* [Check WebPageTest](https://www.webpagetest.org)

* [Free SRE - Tools](https://www.site24x7.com/tools/?src=head-n&pg=home)

* [Check CSP test website](https://csper.io/evaluator) - csper.io/evaluator

* [Check CSP Evaluator](https://csp-evaluator.withgoogle.com) - csp-evaluator with google.com

* [CSP Content Security Policy Generator](https://addons.mozilla.org/en-US/firefox/addon/content-security-policy-gen) - addons.mozilla.org

* [Email](https://github.com/gtbu/Typesetter-5.3-p8/wiki/Php%E2%80%90Mailer#dkim--safety-for-pishing) security [DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) 

* [Browser CSP Test](https://content-security-policy.com/browser-test/) 
***
Some users may get a message that a certificate is unsafe (fopen(): Peer certificate CN=`tp531test.abc' did not match expected CN=`www.tp531test.abc.page' in: /var/www/vhosts/abc/tp531test/tp531test/include/tool/RemoteGet.php on line: 191 ). 

 1.   allow_url_fopen must be enabled: This allows PHP to even try to open a remote URL with fopen(). If this is off, you'll get a different error, or the RemoteGet function will fail silently. 

 2.   The SSL Certificate must be valid: Even with allow_url_fopen enabled, PHP will still perform a security check on the SSL certificate. If the certificate name doesn't match the requested URL (your original CN did not match error), the connection will be blocked. (Include www)

***
##  Cacert  ##

If You get errors of unsafe certification then evtl. a local [cacert.pem](https://curl.se/docs/caextract.html) can help, which has to be renewed periodically.
1. Some providers allow a userspecific php.ini in /cert.
````
curl.cainfo = /cert/cacert.pem
openssl.cafile = /cert/cacert.pem
````
Key Details:

    curl.cainfo: Ensures cURL functions use the specified CA bundle.

    openssl.cafile: Configures OpenSSL (used by PHP's streams, HTTPS, and SSL/TLS contexts).

    Use absolute paths (/cert/cacert.pem) for reliability.

2. Verify File Permissions

Ensure the web server user (e.g., www-data) has read access to the certificate:

bash
sudo chmod 644 /cert/cacert.pem

3. Restart PHP/PHP-FPM

Apply the changes:

bash
* For PHP-FPM (common with NGINX/Apache):
sudo systemctl restart php-fpm.service

* For Apache with mod_php:
sudo systemctl restart apache2

4. Verify Configuration

Create a test.php file in your CMS root with:
````
php
<?php
phpinfo();
````
Access it via browser and search for curl.cainfo and openssl.cafile to confirm the paths.
Optional: Environment-Specific Notes

    If using Docker/Containers, ensure /cert is mounted correctly.

    For shared hosting, place cacert.pem in your home directory and adjust the path (e.g., /home/username/cert/cacert.pem).

This setup ensures PHP uses your custom CA bundle for secure HTTPS requests.

## HSTS ##
*   Browsing history leaks: If a user clicks on an HTTP link to a site, an on-path network observer can see that URL. If the site has an HSTS policy that is enforced, the browser upgrades that URL to HTTPS and the path is not visible to the network observer.
*    Protocol downgrades: If a site redirects from HTTP to HTTPS, an on-path network attacker can intercept and re-write the redirect to keep the browser using plaintext HTTP.
*    Cookie hijacking: On HTTP requests, an on-path network attacker can see and modify cookies. Even if the site redirects to HTTPS, the on-path attacker can inject cookies into the redirect response.


```
htaccess :  

Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" 

php :

header('Strict-Transport-Security: max-age=31536000; includeSubDomains; preload');
````
* [Hstspreload](https://hstspreload.org/)

## Cache header ##

Webserver / Reverse Proxy (Apache / Nginx)

*    Apache (.htaccess oder VHost for the Login-Route):
````
  <IfModule mod_headers.c>
      Header always set Cache-Control "no-store, no-cache, must-revalidate, max-age=0"
      Header always set Pragma "no-cache"
      Header always set Expires "0"
  </IfModule>
````
*    Nginx (Location-Block für Login):
````
  add_header Cache-Control "no-store, no-cache, must-revalidate, max-age=0" always;
  add_header Pragma "no-cache" always;
  expires -1;
````
## CSP ##

A Content Security Policy is a security feature that helps prevent cross-site scripting (XSS) attacks.

There are several implementation methods

1. Entry into page-header as a Meta  like
````
<meta http-equiv="Content-Security-Policy" content="
   default-src 'self';
   img-src 'self' data: cdn.jsdelivr.net unsplash.com *.wikimedia.org;
   font-src 'self' fonts.googleapis.com fonts.gstatic.com;
   script-src 'self' 'unsafe-inline' cdnjs.cloudflare.com;
   style-src 'self' 'unsafe-inline' fonts.googleapis.com;
">
This blocks 95 % of XSS attacks
````
2. A php security header library : Sensitive for php-overloading during attacks (so that the php - code is not executed )

3. Entry into htaccess or Nginx-confg : Safe - but for Nginx You need sudo-rights

* Apache (.htaccess)
````
Header set Content-Security-Policy "default-src 'self'; frame-src 'self' https://archive.org https://*.google.com https://www.youtube.com https://www.youtube-nocookie.com; script-src 'self' 'unsafe-inline' https://archive.org https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://*.google.com https://assets.github.com; style-src 'self' 'unsafe-inline' https://assets.github.com; connect-src 'self' https://archive.org *.archive.org https://*.google.com https://api.github.com; img-src 'self' data: avatars.githubusercontent.com camo.githubusercontent.com https://upload.wikimedia.org *.ytimg.com; font-src 'self' data: https://assets.github.com;"
````

* Nginx (/etc/nginx/sites-available/your-domain.conf)

````
   # Add your Content-Security-Policy header here
  add_header Content-Security-Policy "default-src 'self'; frame-src 'self' https://archive.org https://*.google.com https://www.youtube.com https://www.youtube-nocookie.com; script-src 'self' 'unsafe-inline' https://archive.org https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://*.google.com https://assets.github.com; style-src 'self' 'unsafe-inline' https://assets.github.com; connect-src 'self' https://archive.org *.archive.org https://*.google.com https://api.github.com; img-src 'self' data: img.youtube.com avatars.githubusercontent.com camo.githubusercontent.com https://upload.wikimedia.org *.ytimg.com; font-src 'self' data: https://assets.github.com;" always;

    location / {
        try_files $uri $uri/ =404;
    }

````
The scheme is 
````
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    # ... other server settings ...

    # THIS IS THE CORRECT LINE YOU NEED TO ADD
    add_header Content-Security-Policy "default-src 'self'; frame-src 'self' https://archive.org https://*.google.com; script-src 'self' 'unsafe-inline' https://archive.org https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://*.google.com https://assets.github.com; style-src 'self' 'unsafe-inline' https://assets.github.com; connect-src 'self' https://archive.org *.archive.org https://*.google.com https://api.github.com; img-src 'self' data: img.youtube.com avatars.githubusercontent.com camo.githubusercontent.com; font-src 'self' data: https://assets.github.com;" always;

    location / {
        # This is where your website's files are located
        root /var/www/html;
        index index.html index.htm;
    }

    # ... other settings like SSL if you have them ...
}
````
* [nitinfotech ](https://www.nitinfotech.com/implementing-content-security-policy-csp/)

* [htaccessbook](https://htaccessbook.com/important-security-headers/)

* [content-security-policy](https://content-security-policy.com/)

* [Mozilla CSP Guides](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)

## A small php protection script ##
````
<?php
// Path to the CMS Cache-folder
$cacheDir = __DIR__ . '/data/_cache/login_locks';

if (!is_dir($cacheDir)) {
    mkdir($cacheDir, 0700, true);
}

$htaccessFile = $cacheDir . '/.htaccess';
if (!file_exists($htaccessFile)) {
    file_put_contents($htaccessFile, "Deny from all\n");
}

$ip = $_SERVER['REMOTE_ADDR'] ?? '0.0.0.0';
$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
$uri = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH);

// Only protect the actual login endpoint
if ($method !== 'POST' || $uri !== '/login') {
    return;
}

$key = md5($ip . '|login');
$lockFile = $cacheDir . '/' . $key . '.json';

$limit  = 5;
$window = 5;

$fp = fopen($lockFile, 'c+');
if (!$fp) {
    die('Cannot open lock file.');
}

flock($fp, LOCK_EX);

rewind($fp);
$raw = stream_get_contents($fp);
$data = json_decode($raw, true);

if (!is_array($data) || !isset($data['attempts']) || !is_array($data['attempts'])) {
    $data = ['attempts' => []];
}

$now = time();

$data['attempts'] = array_values(array_filter($data['attempts'], function ($ts) use ($now, $window) {
    return ($now - $ts) < $window;
}));

if (count($data['attempts']) >= $limit) {
    flock($fp, LOCK_UN);
    fclose($fp);

    header('HTTP/1.1 429 Too Many Requests');
    header('Retry-After: 5');
    die('Too many login attempts. Please wait a moment.');
}

// Replace this with your real login check
$loginWasWrong = true;

if ($loginWasWrong) {
    $data['attempts'][] = $now;
} else {
    $data['attempts'] = [];
}

ftruncate($fp, 0);
rewind($fp);
fwrite($fp, json_encode($data));
fflush($fp);

flock($fp, LOCK_UN);
fclose($fp);
?>
````
You can modify the pathes 