<div id="gpx_content" class=" cf"><div id="bread_nav"><div id="ExtraEditArea" class="filetype-text editable_area" data-gp-area-id="" data-gp-section="0"><p d__="">Typesetter currently uses <a class="external" href="http://docs.jquery.com" rel="nofollow">jquery</a> and some custom JavaScript for site functions, but if you're looking to do a little more, JavaScript can be added to Typesetter sites multiple ways.</p>

<ul>
	<li><a href="#WBheaderAdding_to_a_File">Adding to a File</a></li>
	<li><a href="#WBheaderAdding_to_template.php">Adding to template.php</a></li>
	<li><a href="#WBheaderAdding_to_$page-%3Ehead">Adding to $page-&gt;head</a></li>
	<li><a href="#WBheaderAdding_to_$page->head_script">Adding to $page-&gt;head_script</a></li>
	<li><a href="#WBheaderAdding_to_$page->jQueryCode">Adding to $page-&gt;jQueryCode</a></li>
	<li><a href="#WBheaderLoading_a_script_files_using_$page->head_js[]">Loading script files using $page-&gt;head_js[]</a></li>
	<li><a href="#WBheaderAdding_to_Addon.ini">Adding to Addon.ini</a></li>
</ul>

<p>&nbsp;</p>

<p><a id="WBheaderAdding_to_a_File" name="WBheaderAdding_to_a_File"></a></p>

<h2 d__="">Adding to a File</h2>

<p d__="">Javascript can be added directly to a file in Typesetter. This is the best option for users wanting to add scripting to just a few pages. To add &lt;script&gt; tags, start editing your page by clicking the "Edit" button and then click "Source" in the editor once it has loaded. Here you'll be able to see all the HTML of your file and you can add your &lt;script&gt; content as needed. The settings.php of the templates allows to add specific Javascripts of the template.</p>

<p d__="">Note: Typesetter uses HTML Tidy when available to clean the html of your pages. To keep HTML Tidy from removing your &lt;script&gt; content, don't add it as the first part of your document. HTML Tidy prefers, for some reason, to have some HTML before Javascript.<br>
<br>
<strong d__="">Note: </strong>As of Typesetter 5+ you cannot use jQuery inside &lt;script&gt; tags in the content anymore, because jQuery is only loaded later, at the end of the &lt;body&gt; element.<br>
&nbsp;</p>
<a id="WBheaderAdding_to_template.php" name="WBheaderAdding_to_template.php"></a>

<h2 d__="">Adding to template.php</h2>

<p d__="">Adding &lt;script&gt; tags to the template.php file will be most familiar to anyone who has experience with javascript. The template.php file is essentially an html file with some php calls like <em d__="">&lt;?php gpOutput::GetHead() ?&gt;</em>. Here's what an example of a <a href="/Docs/Main/Javascript/Simple_Template.php_File">simple template.php file</a>.</p>

<p d__="">So taking that simple template.php example, all we need to do to add some more javascript is add a &lt;script&gt; tag to the &lt;head&gt; section of the template.php file.</p>

<div><div id="highlighter_84711" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div><div class="line number2 index1 alt1" d__="">2</div><div class="line number3 index2 alt2" d__="">3</div><div class="line number4 index3 alt1" d__="">4</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;head&gt;</code></div><div class="line number2 index1 alt1"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">&lt;?php gpOutput::GetHead(); ?&gt;</code></div><div class="line number3 index2 alt2"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">&lt;script&gt; alert(</code><code class="php string">'hello world'</code><code class="php plain">); &lt;/script&gt;</code></div><div class="line number4 index3 alt1"><code class="php plain">&lt;/head&gt;</code></div></div></td></tr></tbody></table></div></div>

<p d__=""><strong d__="">Important:</strong> Since Typesetter version 5, javascript files will be loaded at the end of the &lt;body&gt; element. While the example above will still work as long as you write plain javascript, it will not when you try to use jQuery. That’s because jQuery will only be loaded later. So the following example will cause an error:</p>

<div><div id="highlighter_517655" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div><div class="line number2 index1 alt1" d__="">2</div><div class="line number3 index2 alt2" d__="">3</div><div class="line number4 index3 alt1 highlighted">4</div><div class="line number5 index4 alt2 highlighted">5</div><div class="line number6 index5 alt1 highlighted">6</div><div class="line number7 index6 alt2" d__="">7</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">&lt;head&gt; </code></div><div class="line number2 index1 alt1"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">&lt;?php gpOutput::GetHead(); ?&gt; </code></div><div class="line number3 index2 alt2"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">&lt;script&gt;</code></div><div class="line number4 index3 alt1 highlighted"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php comments">/* ### IN TYPESETTER 5+ THE FOLLOWING CODE WILL NOT WORK HERE! ### */</code></div><div class="line number5 index4 alt2 highlighted"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">$(document).ready( </code><code class="php keyword">function</code><code class="php plain">(){ </code><code class="php comments">/* your script code */</code> <code class="php plain">}); </code></div><div class="line number6 index5 alt1 highlighted"><code class="php spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="php plain">&lt;/script&gt; </code></div><div class="line number7 index6 alt2"><code class="php plain">&lt;/head&gt;</code></div></div></td></tr></tbody></table></div></div>

<p d__="">So for any jQuery code <strong d__="">do not</strong> use a &lt;script&gt; tag in the head section anymore but use <a href="#WBheaderAdding_to_$page->jQueryCode">$page-&gt;jQueryCode (see below)</a>.</p>

<p><br>
<a name="WBheaderAdding_to_$page->head"></a></p>

<h2 d__="">Adding to $page-&gt;head</h2>

<p d__="">If you're designing a plugin for Typesetter, you won't have access to the template.php. You can add javascript by using the $page-&gt;head variable. While using this method, be sure to append to the $page-&gt;head variable.</p>

<div><div id="highlighter_625434" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$page</code><code class="php plain">-&gt;head .= </code><code class="php string">'&lt;script&gt;alert("hello world")&lt;/script&gt;'</code><code class="php plain">;</code></div></div></td></tr></tbody></table></div></div>

<h3 d__="">Loading external scripts using $page-&gt;head</h3>

<p d__="">This method can also be used to load external JavaScripts (e.g. from a CDN):</p>

<div><div id="highlighter_239637" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$page</code><code class="php plain">-&gt;head .= </code><code class="php string">'&lt;script src="<a href="https://somecdn.com/some-jquery-plugin.js">https://somecdn.com/some-jquery-plugin.js</a>"&gt;&lt;/script&gt;'</code><code class="php plain">;</code></div></div></td></tr></tbody></table></div></div>

<p><br>
<a name="WBheaderAdding_to_$page->head_script"></a></p>

<h2 d__="">Adding to $page-&gt;head_script</h2>

<p d__="">Instead of $page-&gt;head you can also use the $page-&gt;head_script variabe. Omit the &lt;script&gt; tags in this case.</p>

<div><div id="highlighter_247864" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$page</code><code class="php plain">-&gt;head_script .= </code><code class="php string">'alert("hello world");'</code><code class="php plain">;</code></div></div></td></tr></tbody></table></div></div>

<p><br>
<a name="WBheaderAdding_to_$page->jQueryCode"></a></p>

<h2 d__="">Adding to $page-&gt;jQueryCode</h2>

<p d__="">For any JavaScript or jQuery that should be executed when the DOM is ready, append your code to the $page-&gt;jQueryCode variable.</p>

<div><div id="highlighter_209251" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$page</code><code class="php plain">-&gt;jQueryCode .= </code><code class="php string">'$(".myElement").on("click", function(){ alert("Click!"); });'</code><code class="php plain">;</code></div></div></td></tr></tbody></table></div></div>

<p d__="">Since everything here will only be executed after the document.ready event fired, you do not need to wrap your code into $(document).ready( function(){ /* ... */ } );</p>

<p><br>
<a id="WBheaderLoading_a_script_files_using_$page->head_js[]" name="WBheaderLoading_a_script_files_using_$page->head_js[]"></a></p>

<h2 d__="">Loading script files using $page-&gt;head_js[]</h2>

<p d__="">To load JavaScript from a separate file, the best way is to use the $page-&gt;head_js<em> array</em>. This way Typesetter will be able to add your script file to the combined JavaScript file (if "Combine JS Files" is activated in the system configuration).</p>

<div><div id="highlighter_593177" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php variable" d__="">$page</code><code class="php plain">-&gt;head_js[] = </code><code class="php string">'/path/to/your/script.js'</code><code class="php plain">;</code></div></div></td></tr></tbody></table></div></div>
&nbsp;

<p><br>
<a id="WBheaderAdding_to_Addon.ini" name="WBheaderAdding_to_Addon.ini"></a></p>

<h2 d__="">Adding to Addon.ini</h2>

<p d__="">Very similarly to $page-&gt;head, this option can be used to add strings of text to Typesetter pages. The primary difference between this option and $page-&gt;head is that any text added to <em>html_head</em> will be included in all pages once the plugin is installed.</p>

<div><div id="highlighter_500462" class="syntaxhighlighter  ini"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div><div class="line number2 index1 alt1" d__="">2</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="ini comments">;used to add css/js/feed elements to the installation</code></div><div class="line number2 index1 alt1"><code class="ini variable" d__="">html_head</code> <code class="ini plain">= </code><code class="ini string">'&lt;link rel="alternate" type="application/atom+xml" href="../data/_addondata/{$addon}/feed.atom" /&gt;'</code></div></div></td></tr></tbody></table></div>

** Since Typesetter 5.2 the style of a template is a new point of  the addon.ini.

[FrontEndFramework]

name = Css

version = 3

For bootstrap 4 it would be

[FrontEndFramework]

name = Bootstrap

version = 4

</div>

<p>&nbsp;</p>
<a id="WBheaderColorBox" name="WBheaderColorBox"></a>

<h2 d__="">ColorBox</h2>

<p d__="">Typesetter also comes installed with support for <a class="external" href="http://colorpowered.com/colorbox/" rel="nofollow">colorbox</a>. Colorbox can be used to display elements (like images, forms, messages, etc) as an overlay.</p>
<a id="WBheaderFunctions" name="WBheaderFunctions"></a>

<h3 d__="">Functions</h3>

<p>&nbsp;</p>

<div><div id="highlighter_643827" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">common::AddColorBox();</code></div></div></td></tr></tbody></table></div></div>

<p d__="">As of Typesetter 5+ use</p>

<div><div id="highlighter_644376" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">\gp\tool::AddColorBox();</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<p d__="">Add the above php code before</p>

<div><div id="highlighter_537126" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">gpOutput::GetHead();</code></div></div></td></tr></tbody></table></div></div>

<p d__="">As of Typesetter 5+ it might also be</p>

<div><div id="highlighter_450699" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">\gp\tool\Output::GetHead();</code></div></div></td></tr></tbody></table></div></div>

<p>&nbsp;</p>

<p>&nbsp;</p>
<a id="WBheaderComponents" name="WBheaderComponents"></a>

<h2 d__="">Loadable Components</h2>

<p d__="">Typesetter also implements a lot of other components you might want to load and use in your theme or plugin. You can load a single component or multiple ones in one go using a comma separated value. A complete list of all available components can be found <strong><a href="https://github.com/Typesetter/Typesetter/blob/master/include/tool/Output/Combine.php#L14" target="_blank">here</a></strong>.</p>

<p>&nbsp;</p>

<div><div id="highlighter_187956" class="syntaxhighlighter  php"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table cellspacing="0" cellpadding="0" border="0"><tbody><tr><td class="gutter"><div class="line number1 index0 alt2" d__="">1</div><div class="line number2 index1 alt1" d__="">2</div></td><td class="code"><div class="container"><div class="line number1 index0 alt2"><code class="php plain">\gp\tool::LoadComponents(</code><code class="php string">'fontawesome'</code><code class="php plain">);</code></div><div class="line number2 index1 alt1"><code class="php plain">\gp\tool::LoadComponents(</code><code class="php string">'fontawesome,respondjs,bootstrap3-js'</code><code class="php plain">);</code></div></div></td></tr></tbody></table></div></div></div></div>