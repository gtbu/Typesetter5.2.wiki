<div id="ExtraEditArea" class="filetype-text editable_area" data-gp-area-id="" data-gp-section="0" d__=""><p></p><div class="guide"><a id="WBheadergpEasy_Themes" name="WBheadergpEasy_Themes"></a>

<h3 d__="">gpEasy Themes</h3>
<a id="WBheaderUsing_Themes" name="WBheaderUsing_Themes"></a>

<h4 d__="">Using Themes</h4>

<ul>
	<li><a href="/Docs/Themes_and_Layouts">Introduction</a></li>
	<li><a href="/Docs/Footer%20Links">Footer Links</a></li>
	<li><a class="external" href="/Special_Addon_Themes">Download Themes</a></li>
</ul>
<a id="WBheaderCreating_Themes" name="WBheaderCreating_Themes"></a>

<h4 d__="">Creating Themes</h4>

<ul>
	<li><a href="/Docs/Theme_Creation_Guide">Theme Creation Guide</a></li>
	<li><a href="/Docs/Anatomy%20of%20a%20Theme">Anatomy of a Theme</a></li>
	<li><a href="/Docs/Output%20Functions">Output Functions</a>
	<ul>
		<li><a href="/Docs/Menu_Options">Menu Options</a></li>
	</ul>
	</li>
	<li><a href="/Docs/Share%20Add-ons">Share Your Theme</a></li>
	<li><a href="/Docs/Themes/Suggestions">Suggestions</a></li>
</ul>
</div>
 There are a variety of output functions available to theme builders. Some you'll need to include for proper site functioning, while others can be mixed.<p></p>
<a id="WBheaderNecessary_Functions" name="WBheaderNecessary_Functions"></a>

<h3 d__="">Necessary Functions</h3>

<p>&nbsp;</p>

<div><div id="highlighter_527168" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php </code><code class="php variable" d__="">$page</code><code class="php plain">-&gt;GetContent(); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd d__="">This function outputs the primary content of each page.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_585147" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::GetHead(); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd d__="">This function will output the necessary meta, style and link information found in the &lt;head&gt; tag of the html document.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_158285" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::GetAdminLink(); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd d__="">This function will output the Login link so users can log in as administrators.</dd>
</dl>
<a id="WBheaderMenu_Output" name="WBheaderMenu_Output"></a>

<h3 d__="">Menu Output</h3>

<p>&nbsp;</p>

<div><div id="highlighter_177837" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'Menu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd d__="">Outputs only the top level links.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_967818" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'FullMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd d__="">Outputs all links within the user's menu.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_439363" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'SubMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs all 2nd and 3rd level links within the selected group.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_575865" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'ExpandMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outpus all 1st level links and the 2nd and 3rd level links within the selected group.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_510477" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'ExpandLastMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs all 1st and 2nd level links and the 3rd level links within the selected group.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_955093" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'TopTwoMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs all the 1st and 2nd level links.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_916635" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'BottomTwoMenu'</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs all the 2nd and 3rd level links.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_800932" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'MiddleSubMenu'</code><code class="php plain">);&nbsp; ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs only the 2nd level links when the 1st level parent is selected.</dd>
</dl>

<p>&nbsp;</p>

<div><div id="highlighter_452549" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'BottomSubMenu'</code><code class="php plain">);&nbsp; ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Outputs only the 3rd level links when the 2nd level parent is selected.</dd>
</dl>

<p>Additional <a href="/Docs/Menu_Options">menu formatting options</a> are available.</p>
<a id="WBheaderHTML_Content_Areas" name="WBheaderHTML_Content_Areas"></a>

<h3>HTML Content Areas</h3>

<p>&nbsp;</p>

<div><div id="highlighter_520577" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Get(</code><code class="php string">'Extra'</code><code class="php plain">,string </code><code class="php variable" d__="">$area</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>Where $area is the name of a content area. 'Header', 'Footer', 'Side_Menu' are all standard areas. Additional areas can be added just by changing the value of <em>area</em>.</dd>
</dl>

<p>You can find a brief tutorial on how to add unique header and/or side menu on a per page basis in the forum here: <a class="external" href="http://www.gpeasy.com/index.php/Special_Forum?show=t116">[1]</a>.</p>
<a id="WBheaderImages" name="WBheaderImages"></a>

<h3>Images</h3>

<p>&nbsp;</p>

<div><div id="highlighter_327887" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::GetImage( string </code><code class="php variable" d__="">$image_path</code> <code class="php plain">, </code><code class="php keyword">array</code> <code class="php variable" d__="">$html_attributes</code> <code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>New in Typesetter 3.5b2, the GetImage() function allows designers to add images to themes in a way that allows end users to easily edit and customize the image. Outputs an &lt;img /&gt; tag.</dd>
</dl>

<dl>
	<dt>$image_path</dt>
	<dd>The path to the image relative to the theme's root folder. If the image is located in at <em>/themes/theme_name/theme_color/image.png</em>, then the path for the image would be /theme_color/image.png.</dd>
	<dt>$html_attributes</dt>
	<dd>An array of html attributes to be used in the &lt;img /&gt; tag. <strong>Note: </strong>Typesetter uses the id attribute for inline editing.</dd>
</dl>
<a id="WBheaderText_Areas" name="WBheaderText_Areas"></a>

<h3>Text Areas</h3>

<p>&nbsp;</p>

<div><div id="highlighter_510447" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::Area(string </code><code class="php variable" d__="">$area_name</code><code class="php plain">, string </code><code class="php variable" d__="">$html</code><code class="php plain">); ?&gt;</code></div></div></td></tr></tbody></table></div></div>
...

<div><div id="highlighter_95233" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;?php gpOutput::GetArea(string </code><code class="php variable" d__="">$area_name</code><code class="php plain">, string </code><code class="php variable" d__="">$area_text</code><code class="php plain">);&nbsp; ?&gt;</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<dl>
	<dd>These two can be used used in combination to define and output a draggable area with custom html and editable text.</dd>
</dl>

<p>This line of code defines an area named <em>My_Html_Area</em> that contains the html <em>&lt;div class="my_html_area"&gt;%s&lt;/div&gt;</em></p>

<div><div id="highlighter_538769" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">gpOutput::Area(</code><code class="php string">'My_Html_Area'</code><code class="php plain">,</code><code class="php string">'&lt;div class="my_html_area"&gt;%s&lt;/div&gt;'</code><code class="php plain">);</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<p>Then using this line of code, we can retrieve that html, in a user draggable wrapper with editable text.</p>

<div><div id="highlighter_24056" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">gpOutput::GetArea(</code><code class="php string">'My_Html_Area'</code><code class="php plain">,</code><code class="php string">'This Text'</code><code class="php plain">);</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<p>The result will be an area in your template that a user can do two things with:</p>

<ul>
	<li>Edit the text "This Text"</li>
	<li>Drag 'n drop the whole area to their desired location within their theme.</li>
</ul>

<p><strong>Note:</strong> gpOutput::Area() should be called before any other output functions are used in your template. Before &lt;head&gt;label and enclosed on php calls</p>
<a id="WBheaderDesigning_for_Arrangeable_Content" name="WBheaderDesigning_for_Arrangeable_Content"></a>

<h3>Designing for Arrangeable Content</h3>

<p>By default, most of the areas outlined above can be rearranged by the user within Typesetter's administration scripts. To prevent users from being able to move an area in your theme, you can precede the function call with <strong>$GP_ARRANGE = false;</strong>. Example:</p>

<div><div id="highlighter_573948" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div><div class="line number2 index1 alt1" d__="">2</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$GP_ARRANGE</code> <code class="php plain">= false;</code></div><div class="line number2 index1 alt1"><code class="php plain">gpOutput::Get(</code><code class="php string">'Menu'</code><code class="php plain">);</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<p>&nbsp;</p></div>