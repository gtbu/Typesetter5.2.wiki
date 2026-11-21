Typesettercms has _inbuilt themes_ under /themes and until 2022 the option to load themes from the now closed (caution now casino-page!) Typesetterms.com repository. 
Such Themes landed under data/_themes/crypted-theme-directory-name.  It is still possible to make such a directory manually und then unpack the content of any theme. Such themes appear then at the end of the available themes list - evtl. first under themepage 2.

A typesetter theme has some basic files
1. [Addon.ini](https://github.com/gtbu/Typesetter5.2/wiki/Addon-Dev-%E2%80%93-Addon.ini) for name and parameters and registration
2. template.php for the theme-structure 
3. settings.php for php-code-settings  (include Javascripts and some parameters) : Automatic included in template.php ( Output.php line 406 (public static function TemplateSettings() ... IncludeScript... )
4. Evtl. further php-files which are included in settings.php or template.php.
5. style.css or style.scss or style.less for Css-styling.

* **Multi-color-themes** have a standard template.php and "color"-subdirectories with another template.php or only different styles.

* Typesettercms supports besides css the [Bootstrap Framework](https://www.w3schools.com/bootstrap5/bootstrap_get_started.php) 3 , 4 and 5 with the inbuilt scss-compiler.

* Typesetter 5.3 supports since 8/25 Less 3.13.1 with an inbuilt less-php-compiler.

* A theme has a clear structure : Head - Navigation - Content (evtl. with sidebar) - Footer . 

For the navigation exists a simple Navwalker as shown for example in [this Bootstrap theme](https://github.com/gtbu/typesetter-5.3-p8/blob/main/themes/Bootswatch5.2_Scss/template.php#L60), which allows to add specific styles.