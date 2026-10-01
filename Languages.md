Typesetter5 has language files in the (language)[https://github.com/gtbu/Typesetter5.2/tree/master/include/languages] folder. 


In the code You can write : 
````
msg($langmessage['OOPS'].' (Invalid Gadget)');

or 

\gp\tool\Output::$inline_vars['colorbox_lang'] = [
				'previous'	=> $langmessage['Previous'],
				'next'		=> $langmessage['Next'],
				'close'		=> $langmessage['Close'],
				'caption'	=> $langmessage['caption'],
				'current'	=> sprintf($langmessage['Image_of'],'{current}','{total}')
			];

````