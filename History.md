 **Typesetter CMS** is a flat file CMS released under the [GNU General Public License](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) version 2.

### History

Typesetter CMS started 2008 as **Gpeasy CMS**, a free and open-source content management system (CMS) for PHP 4 under GPL V2 - license. You can still see this today in the many variables that begin with `gp_`.

Gpeasy was developed by [Joshua Schmid](https://github.com/oyejorge) who opened a forum on gpeasy.com in 2010. 

The distribution was at first hosted on [SourceForge](https://sourceforge.net/projects/gpeasy/).
Since 2013 it was also hosted on GitHub with [version 4.3](https://github.com/Typesetter/Typesetter/releases/tag/v4.3b1)

Gpeasy is characterized by its quick setup without much configuration and its user-friendliness (Wysiwyg-page-editor). It has a clear logical division into themes, addons and data as well as the kernel in the include directory.

It uses a jquery-UI-based dashboard with a simple multilanguage - multi-user content management with detailed rights assignment. 

As a flat-file-Cms Gpeasy creates a separate php-file for each page. This makes page access fast without file caching. <br>
The built-in pagemanager shows the page tree visually and makes the creation of new pages particularly easy. It allows to move the pages with the mouse. The individual leaves of the tree can be provided with meta information and since 2018 with classes.

A special feature is that several menus can be created and several menu variants can be selected, which can be positioned at different positions in the theme. In addition, Gpeasy has the [CKEditor 4](https://github.com/gtbu/Ckeditor-4-Typesetter) with WYSIWYG mode directly in the page. 

At the top of the pages is a history-button and a button for the creation of additional extra areas that can be edited with the Ckeditor.

### Typesetter CMS 

In 2015, Jürgen Krausz from Grafik Krausz in Graz, Austria, took over the development of GPEASY CMS and renamed it Typesetter CMS. He extended it with:
* embedded [Less compiler](https://github.com/wikimedia/less.php)
* embedded [Scss-PHP-compiler](https://github.com/scssphp/scssphp)
* [Bootstrap framework](https://github.com/twbs/bootstrap) as standard for the themes (beside normal css3).
* [Elfinder 2 filemanager](https://studio-42.github.io/elFinder/#elf_l1_Lw) - later since 5.2
* Improved registration for plugins and themes
* Encrypted Login
At that time, the development was hosted on GitHub and Joshua Schmid closed gpeasy.com and opened the website typesettercms.com with a forum and plugins and themes to download and publish.

### Fork on GitHub 

In 2020, Grafik Krausz gave up web development, and due to the Ukraine war, three other co-developers from Ukraine also dropped out. Typesetter 5.2 supported at that time PHP up to version 7.4 and jQuery 2.24.  

However, Typesetter CMS was forked here on GitHub. This allowed the CMS to be further developed and updated for newer PHP versions, bugs to be fixed and new features to be added. The actual [version 5.3](https://github.com/gtbu/Typesetter-5.3-p8) is one of the fastest CMSs with [Pagespeed over 90%](https://pagespeed.web.dev/analysis/https-cms-2ix-ch/gqqhrlc9zi?form_factor=mobile) without special htacess-caching-parameters. 

[Version 5.3](https://github.com/gtbu/Typesetter-5.3-p8) supports now
* PHP 8.x
* jQuery UI 14.2 and jQuery 3.6.4
* Bootstrap - Framework 3.4 – 5.3
* Scssphp 2.10
* Lessphp 3.13 (before 2.53)
* [[CKEditor]] 4.22 (with easy plugin-addition and skin-switching)
* Elfinder 2.1 filemanager
* a Sil-Fonts - Repo
* [PhpMailer 7.1](https://github.com/PHPMailer/PHPMailer) with [G-Recaptcha v2](https://github.com/gtbu/Typesetter-5.3-p8/wiki/Google-Recapcha-v2%E2%80%903-and-spam) and a Spam-Math-Plugin (under 'available plugins')

In 2024, Joshua Schmid closed typesettercms.com and the distribution is now only here at Github.

### Literature 

* [Abschlussarbeit](https://eplus.uni-salzburg.at/Abschlussarbeiten/content/titleinfo/11334441/full.pdf) 3.6 3.6 Typesetter CMS at phyexp.physikdidaktik.info 
* [Typesetter reference guide](https://www.derekswebdesign.com.au/data/_uploaded/guides/Typesetter%20CMS%20(Dereks%20Web%20Design).pdf )

### External  Links  

* [Gratis CMS](https://www.gratis-cms.com/gpeasy-cms/gpeasy-cms-1172.htm) -  gpEasy CMS
* [Typesettercms usage statistics](https://w3techs.com/technologies/details/cm-gpeasy)
* [Internetblogger](https://internetblogger.de/2017/09/erste-erfahrungen-flat-file-cms-typesetter-erste-einschaetzung/) : Erste Erfahrungen mit Typesetter CMS
* [Typesetter 5.2 - Anleitung](https://www.webks.de/docs/typesetter-dokumentation-einleitung)
* [Cmscritic](https://cmscritic.com/flat-file-cms) : List of the best flat file cms
* [Softaculous](https://softaculous.com/demos/typesetter) : Typesetter demo with login
* [How to install Typesetter at Ubuntu 21.4](https://www.youtube.com/watch?v=BPIN8GWFIDg)