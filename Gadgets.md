[Gadgets:](https://github.com/gtbu/Typesetter5.2/wiki/Addon-Dev-%E2%80%93-Plugin-Pages#gadgets) are content elements of addons (like : Back2Top_Button ; Simple-Blog). They can be added to the layout via Layout Manager (Extra-Area -> Insert -> Gadget) or to the content via _File Include sections_ or direct in the template.php at the place where they should appear (though sometimes not because of unprecise programming of the authors).

[Variable :](https://github.com/gtbu/Typesetter5.2/wiki/General-Dev-%E2%80%93-Variables)  $GP_GETALLGADGETS ; boolean : Normally used in a theme's settings.php file to define if all available Gadgets should be loaded by default (for testing which gadget-areas are available).

The **Gadget - Name** stands in the **addon.ini** of the plugin like [Gadget:Easy_Comments] --> Easy_Comments  .  It is not the name of the first line !  Gadgets are also used in themes like bootstrap4.

* Old : gpOutput::Get('Gadget','Gadget_Name'); 
* Now Typesetter 5.2+ : gpOutput::GetGadget('Gadget_Name'); 

1071 [output.php](https://github.com/gtbu/Typesetter5.2/blob/master/include/tool/Output.php#L1071) public static function GetGadget($id)

### Gadgets in single Pages
If you want to add a gadget to a specific page, navigate to that page. At the top, under "[Sections](https://github.com/gtbu/Typesetter5.2/wiki/Sections)," you will find the area selection. <br>
Click on "File include" button!![>>](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Cms/section-include.png) or ![new](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Cms/file-gadget.png) of the selectable areas; This adds an area. <br>

If You edit the area -  via the _section-list_ --> File include --> pen in the right corner or direct in the page - , a dropdown menu (with scroll down) will appear from which you can select the gadget, and then save and publish. <br>
(You cannot copy the source code of the inserted gadget into a sidebar or footer—though inserting PHP into the page is blocked [via rmPHP](https://github.com/gtbu/Typesetter5.2/wiki/PHP-or-JS-in-editable-areas) for security reasons.)

### Gadgets in Extra Areas 
In this case You go to _Themes -> Manage_ where you see the installed themes. Choose a theme, then in the list :  _Edit this layout_ : A window with right sidebar for the custom.(s-)css opens. Klick at an _Extra Area_ and you see two Insert - Remove - Buttons. Klick at Insert , and a window with header : "Extra contents, _Gadgets_, LinkMenus, Custom menu" opens. Just choose _Gadgets_ and then the registered Gadget in the list. --- and _Save_.

###  CMS Built-in Gadgets are : 
*  Contact
*  Search
*  Admin Link
*  Login Link

***

1248 [output.php](https://github.com/gtbu/Typesetter5.2/blob/master/include/tool/Output.php#L1248) 
````
public static function Area($name,$html)
````
Several code-examples are in the [Bootstrap4-Theme](https://github.com/gtbu/Typesetter5.2/blob/master/themes/Bootstrap4/settings.php) !
````
In **settings.php** :
ob_start();
gpOutput::GetGadget('Search');
$area_content = ob_get_clean();
gpOutput::Area('Search-Gadget', $area_content);
````
* and in the **template.php** (in this case behind the menu : gpOutput::Get('TopTwoMenu'); )  
````
gpOutput::GetArea('Search-Gadget', ''); 
````
1259 [output.php](https://github.com/gtbu/Typesetter5.2/blob/master/include/tool/Output.php#L1259) 
````
public static function GetArea($name, $text)
````

[or](https://github.com/gtbu/Typesetter5.2/blob/master/themes/Bootstrap4/starter/template.php#L124) : 
<pre>if( gpOutput::GadgetExists('Simple_Blog') ){ gpOutput::GetArea('Simple-Blog-Gadget', ''); }  </pre>
// as defined in settings.php						}

* Other examples are in the [Bootstrap4-Theme](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/themes/Bootstrap4/footer/template.php#L155)

* Evtl. it is necessary to put the php-call at a specific position of the code (like page-button in the footer)

* or in the template.php
```` 
if (class_exists('gpOutput') && method_exists('gpOutput', 'GetGadget')) {
		gpOutput::GetGadget('gadgetname');}
````
* Sometimes gpOutput::Flush(); can improve speed

