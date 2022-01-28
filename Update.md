If You want to update from 5.1 to my TP 5.2 (only php7.3 and 7.4)

A . First make a backup under tools and install Filezillla-portable (doesnt omit some filetypes and stabilizes the connection) at Your PC

B. Rename the gpconfig.php to gpconfig.old and copy the new gpconfig.php there (ftp)

C. Rename the /include-directory to include.old and copy the 5.3-include directory parallel

Problems : Some templates and plugins of 5.1 and some manually installed ckeditor-plugins may be so old and outdated that they do not function or that the new CMS will hang (written for php4 or old JS : otherwise i would develop a core-update-plugin for /include)

*** After successful core-update You should update /addons and /themes --- BUT NOT overwrite /data !!! (or themes or templates which You modified).
* Plugins from web-installation are under data/_addoncode ; such themes are under data/_themes.

***  Safer is a process which first updates stepwise to my 5.1.1 (also in this git ; also the templates and addons (NOT the _data - directory!!!) or to my 5.2 (php7.3 or 7.4) - and then the templates and plugins

*** If You still use php 5.6 or 7.2 then You should do all this with the github.com/Typesetter - master.
