Typesetter comes with several bootstrap - templates which are comiled with the inner Less- or Scss-Compilers, which add no vendor - prefixes. 
But the official bootstrap.css has inbuilt vendor - prefixes. 
* The bootstrap4-compiler of RC5.2 has now (manually added ) automatic vendor - prefixes. (The Smartstrap-templates use the bootstrap.css but have no prefixes for the stylesheet.)

There are several solutions : 
* add a CSS preprocessor like ([Crush](https://github.com/peteboere/css-crush)) and rewrite the minification - process ( for non - bootstrap templates there is a online prefixer ).
* Another solution would be to add [Lera Veraous's Prefixer](https://github.com/LeaVerou/prefixfree) to the templates.
