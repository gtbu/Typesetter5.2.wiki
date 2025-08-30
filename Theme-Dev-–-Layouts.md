A typesetter theme has 
1. [Addon.ini](https://github.com/gtbu/Typesetter5.2/wiki/Addon-Dev-%E2%80%93-Addon.ini) for name and parameters and registration
2. standard template.php for the theme-structure
3. settings.php for php-code-settings  (include Javascripts etc.) : Automatic included in template.php ( Output.php line 406 (public static function TemplateSettings() ... IncludeScript... )
4. style.css or style.scss or style.less for Css-styling.
5. Evtl. further php-files which are included in settings.php or template.php.

* **Multi-color-themes** have a standard template.php and "color"-subdirectories with another template.php and more.

* Typesetter supports [Bootstrap Framework](https://www.w3schools.com/bootstrap5/bootstrap_get_started.php) 3 , 4 and 5 with the inbuilt scss-complier.

* It supports Less 3.10 with an inbuilt less-compiler.

