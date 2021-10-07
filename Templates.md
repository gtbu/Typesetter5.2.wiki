Typesetter comes with several bootstrap - templates which are comiled with the inner Less- or Scss-Compilers, which add no vendor - prefixes. 
But the official bootstrap.css has inbuilt vendor - prefixes, because it uses Autoprefixer during the compilation-process. 

* The bootstrap4-compiler of Typesetter 5.2 has now (with manually added mixins) automatic vendor - prefixes. (The Smartstrap-templates use the bootstrap.css but have no prefixes for the stylesheet.)

There are several solutions : 
* add a CSS preprocessor like ([Crush](https://github.com/peteboere/css-crush)) and rewrite the minification - process  - not for users.

* Another solution would be to add [Lera Veraous's Prefixer](https://github.com/LeaVerou/prefixfree) to the templates([Limitations](https://projects.verou.me/prefixfree/#jquery)).
* [HTML - Autoprefixer](https://github.com/devinus/html-autoprefixer) (old)
* [Standalone - Js](https://raw.github.com/ai/autoprefixer-rails/master/vendor/autoprefixer.js)

* Paste the styles.cs into a [Online-Prefixer](http://www.cssdrive.com/cssautoprefixer/).

== Template Development ==

A skeleton theme contains four files and one subfolder:

    ../skeleton/template.php
    ../skeleton/settings.php
    ../skeleton/Addon.ini
    ../skeleton/Color/style.css

The template.php file contains the html and php calls to organize your theme. There are a number of [Output functions](https://github.com/gtbu/Typesetter5.2/wiki/Theme-Dev-%E2%80%93-Output-Functions) available, but 3 are needed : $page->GetContent(), gpOutput::GetHead(), gpOutput::GetAdminLink().

* Here's an example of a very minimal template.php file.

< !DOCTYPE html><br>
  < html lang="en"><br>
    < head><br>
      < ?php gpOutput::GetHead(); ?> <br>
    < /head><br>
    < body> <br>
    < ?php $page->GetContent(); ?><br>
    < ?php gpOutput::GetAdminLink(); ?><br>
  < /body>
< /html>

*The settings.php is for addition of js-files (also css-possible which are then not minified) 

*The [Addon.ini](https://github.com/gtbu/Typesetter5.2/wiki/Addon-Dev-%E2%80%93-Addon.ini) file is not required for your theme to work unless you want to upload it to typesettercms.com.
