Typesetter has inbuilt debugging : To activate, You have to edit the gpconfig.php in the root-directory.

* 169 defined('gpdebug') or define('gpdebug',true);

* 177 define('gpdebugjs',false); ---> Typesetter CMS outputs uncompressed javascripts when gpdebugjs is set to true (if you are logged in).

* evtl. 186 @ini_set('display_errors',1); <- also a hook in the CMS

* 206 define('notify_deprecated',true);  -- set to false if You dont not want to see deprecation-popups (deprecations are bugs in the next php-version ( in php-8 this is php-9)

***

* W3schools has published about [PHP-Errorhandling](https://www.w3schools.com/php/php_error.asp) .

* For PHP exist further possibilities with free tools like xdebug and [Online-debugger](https://sandbox.onlinephpfunctions.com/). 

* Tools like phpstorm cost monthly fees. For the free [Visual Studio Code](https://github.com/microsoft/vscode) - IDE exists plugins like php-codesniffer.

* A Mozilla - site about [css-debugging](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Debugging_CSS) with firefox