Typesetter has editable areas, the page-content and "Extra areas" which must be configured in the Cms and are then also editable in the pages. <br>
The core only recognizes ExtraAreas in data/_extra (function AreaExists). If a theme contains multiple layout PHP files that reference components like the header, sidebar, top bar, or other extras via `GetExtra('...')`, you must create the corresponding files under `data/_extra` for each of these areas during the theme installation process or manually. As of November 2026, this is handled automatically in the master branch during theme installation.

![Editable Extra Areas](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Cms/extra.jpg)

After adding and editing, these areas still need to be published!

* You can insert [Gadgets](https://github.com/gtbu/Typesetter5.2/wiki/Gadgets) into such Areas, and also edit Text and insert images manually.

* A special type of Typesetter extra-areas are the [sections](https://github.com/gtbu/Typesetter5.2/wiki/Sections).