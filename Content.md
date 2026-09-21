The content of a content-page is directly edited and the published.

1. [Ckeditor 4](https://github.com/gtbu/Ckeditor-4-Typesetter) is activated with a right mouse-touch and allows direct editing of a page (and of the source-code). 

2. At the right top of a page is a menu-point , which allows the adding of specific blocks ([Custom sections)](https://github.com/gtbu/CustomSections-23) to the content of a page. 

3. Typesetter has further several types of Extra-content like [Extra Areas](https://github.com/gtbu/Typesetter5.2/wiki/Extra-Areas). 

In the CMS - pages, several additional elements are available in the top left submenu under "Extra content" that can be edited there - and then must be published (important)

#### Php in the content 
* External PHP code can only be placed in `template.php` and the automatically included `settings.php`. It is not possible to insert PHP code via CKEditor or its source code function. 
* In [Files.php](https://github.com/gtbu/typesetter-5.3-p8/blob/main/include/tool/Files.php#L486) 496 self::rmPHP($text); and 513 public static function rmPHP(&$text){.. this capability is disabled because it would open the door for untrusted users to introduce malicious code. With other commercial CMS platforms, it may be possible to include functions from a certified list. 
* So the experienced user can modify line 496 for himself....