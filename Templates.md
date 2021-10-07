Typesetter comes with several bootstrap - templates which are comiled with the inner Less- or Scss-Compilers, which add no vendor - prefixes. 
But the official bootstrap.css has inbuilt vendor - prefixes, because it uses Autoprefixer during the compilation-process. 

* The bootstrap4-compiler of Typesetter 5.2 has now (with manually added mixins) automatic vendor - prefixes. (The Smartstrap-templates use the bootstrap.css but have no prefixes for the stylesheet.)

There are several solutions : 
* add a CSS preprocessor like ([Crush](https://github.com/peteboere/css-crush)) and rewrite the minification - process  - not for users.

* Another solution would be to add [Lera Veraous's Prefixer](https://github.com/LeaVerou/prefixfree) to the templates([Limitations](https://projects.verou.me/prefixfree/#jquery)).
* [HTML - Autoprefixer](https://github.com/devinus/html-autoprefixer) (old)
* [Standalone - Js](https://raw.github.com/ai/autoprefixer-rails/master/vendor/autoprefixer.js)

* Paste the styles.cs into a [Online-Prefixer](http://www.cssdrive.com/cssautoprefixer/).
