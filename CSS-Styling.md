The Typesetter CMS includes CSS3 themes and various Bootstrap themes. Of course, other CSS frameworks also work.  A Bootstrap-offline-documentation is [Github](https://github.com/g7sim/bootstrap-offline-docs-25).

 Css styling happens within the styles.css (.scss, .less) in the template folder (/themes/template-name  or /data/_themes/template-name) or in the layout - editor in the right top corner of the single site(custom.css, which is added automatic). 

You can follow the loading of the CSS-files and the generated code in the debugger of the browser (right mousekey : klick at element on the page -> inspect) . If You want to see the areas, you can temporarly add 
<pre> 
 * {
    outline: 1px solid red;
} 
</pre> to the top of the stylesheet

* As Typesetter has inbuilt compilers for LESS and SCSS, the stylesheet-format can be css ,less or scss, which are automatic chosen.

* If You want to style a leave (' li ') in the pagemanger, You have the possibility to add classes to each individual ' li - Element ' : 
The menu - point : _Menu Output - classes_ allows to add custom - classes to each li. You can so for example add icons like li.custom1::before {...}.

* More [mixins](https://github.com/uswds/uswds/tree/837f00f318784d180748414c4ddebf915776bc02/src/stylesheets/core/mixins) (untested with Typesetter)

* [Responsive standard Css-grid](https://wiki.selfhtml.org/wiki/CSS/Tutorials/Grid/responsive_Raster_ohne_Media_Queries) 
* [a flexbox - solution](https://github.com/kristoferjoseph/flexboxgrid) and a [small css- library ](https://github.com/pure-css/pure/) with a grid inside