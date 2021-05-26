<div data-view-component="true" class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">          <div id="wiki-body" class="gollum-markdown-content">
              <div class="markdown-body">
                <h3 d__="">
<a id="user-content-use-global-variable_name-in-your-functions-to-access-them" class="anchor" href="#use-global-variable_name-in-your-functions-to-access-them" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Use <code>global $variable_name;</code> in your functions to access them.</h3>
<h3 d__="">
<a id="user-content-common-variables" class="anchor" href="#common-variables" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Common Variables</h3>
<table role="table">
	<thead>
		<tr>
			<th scope="col" d__="">Variable Name</th>
			<th scope="col" d__="">Type</th>
			<th scope="col" d__="">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><em d__="">$config</em></td>
			<td d__="">array</td>
			<td d__="">Array of the CMS main configuration</td>
		</tr>
		<tr>
			<td><em d__="">$dataDir</em></td>
			<td d__="">string</td>
			<td d__="">Absolute file system path to your Typesetter installation.<br>
			Usually sth. like '/var/www/html' or '/home/user234/www'</td>
		</tr>
		<tr>
			<td><em d__="">$dirPrefix</em></td>
			<td d__="">string</td>
			<td d__="">Subdirectory/subdirecories part of the Typesetter installation relative to the webhosts Document Root. If Typesetter is installed in a subdirecory, e.g.&nbsp; '/var/www/html/<strong>Typesetter/Test/</strong>[cms files here]' and the web URL is 'http://my.domain.name/<strong>Typesetter/Test</strong>', $dirPrefix will be '<strong>Typesetter/Test</strong>'. Empty if installed in the Document Root.</td>
		</tr>
		<tr>
			<td><em d__="">$get_all_gadgets_called</em></td>
			<td d__="">boolean</td>
			<td d__="">Indicates if \gp\tool\Output::GetAllGadgets() was called, usually in template.php</td>
		</tr>
		<tr>
			<td><em d__="">$gpAdmin</em></td>
			<td d__="">array</td>
			<td d__="">Array of information about the current logged-in user. <em>NULL </em>if not logged-in.</td>
		</tr>
		<tr>
			<td><em d__="">$gp_admin_html</em></td>
			<td d__="">string</td>
			<td d__="">HTML of all of Typesetter’s Admin UI elements. <em>NULL </em>if not logged-in.</td>
		</tr>
		<tr>
			<td><em d__="">$GP_ARRANGE</em></td>
			<td d__="">boolean</td>
			<td d__="">
<em>true</em> if a menu can be moved or deleted in a theme using Layout Editor. Normally <em>false</em> by default in most themes in order to prevent accidential deletion of the main navigation. See template.php of your theme.</td>
		</tr>
		<tr>
			<td><em d__="">$GP_GETALLGADGETS</em></td>
			<td d__="">boolean</td>
			<td d__="">Normally used in a theme's settings.php file to define if all available Gadgets should be loaded by default.</td>
		</tr>
		<tr>
			<td><em d__="">$gp_index</em></td>
			<td d__="">array</td>
			<td d__="">Array of page titles as keys and page indexes as values. Sth. like …
			<pre>array(
   'Home' =&gt; 'a',
   'About' =&gt; 'b',
   'Child_Page' =&gt; 'c',
   'Site_Map' =&gt; 'special_site_map', 
   […]
)</pre>
			</td>
		</tr>
		<tr>
			<td><em d__="">$gpLayouts</em></td>
			<td d__="">array</td>
			<td d__="">Array of information about currently installed Layouts</td>
		</tr>
		<tr>
			<td><em d__="">$gp_menu</em></td>
			<td d__="">array</td>
			<td>
			<p d__="">Array of page indexes and levels in the Main Menu. Sth. like …</p>
			<pre d__="">array( 
    'a' =&gt; array( 'level' =&gt; '0' ), 
    'b' =&gt; array( 'level' =&gt; '0' ), 
    'c' =&gt; array( 'level' =&gt; '1' ),
    […]
)
</pre>
			</td>
		</tr>
		<tr>
			<td><em d__="">$GP_MENU_CLASS</em></td>
			<td d__="">string</td>
			<td d__="">CSS class name of a menu's topmost &lt;ul&gt; element. Defaults to 'menu_top' but is usually overridden by Bootstrap-based themes. Only available late, when template.php is processed.</td>
		</tr>
		<tr>
			<td><em d__="">$GP_MENU_CLASSES</em></td>
			<td d__="">array</td>
			<td d__="">Array that defines CSS class name for a menu's html elements (&lt;ul&gt;, &lt;li&gt; and &lt;a&gt; tags). Normally only used in template.php prior to menu output.</td>
		</tr>
		<tr>
			<td><em d__="">$GP_MENU_LINKS</em></td>
			<td d__="">string</td>
			<td d__="">Used for link formatting in menus. Defaults to ```<a href="%7B%24href_text%7D" title="{$title}">{$label}</a>``` but can be overridden in template.php, e.g. in order to prevent rendering title attributes.</td>
		</tr>
		<tr>
			<td><em d__="">$gp_not_writable</em></td>
			<td d__="">array</td>
			<td d__="">Array of not writable files. Used for error message output.</td>
		</tr>
		<tr>
			<td><em d__="">$gpOutConf</em></td>
			<td d__="">array</td>
			<td d__="">Array with information about available menu configurations.</td>
		</tr>
		<tr>
			<td><em d__="">$gp_titles</em></td>
			<td d__="">array</td>
			<td>
			<p d__="">Array with information about all (non-admin) pages' indexes, labels, types, layouts and visibility. Looks like …</p>
			<pre d__="">array(
  'a' =&gt; array(
    'label' =&gt; 'Home',
    'type' =&gt; 'text' 
  ),
  'b' =&gt; array(
    'label' =&gt; 'About',
    'type' =&gt; 'text'
  ),
  […],
 'f' =&gt; array(
   'label' =&gt; 'Hidden',
   'type' =&gt; 'text',
   'vis' =&gt; 'private'
  ),
  'special_contact' =&gt; array( 
    'type' =&gt; 'special', 
    'label' =&gt; 'Contact' 
  ),
  […]
)</pre>
			</td>
		</tr>
		<tr>
			<td><em d__="">$langmessage</em></td>
			<td d__="">array</td>
			<td d__="">Predefined terms in the configured user interface language.</td>
		</tr>
		<tr>
			<td><em d__="">$languages</em></td>
			<td d__="">array</td>
			<td d__="">Available languages Typesetter has a translation for.</td>
		</tr>
		<tr>
			<td><em d__="">$linkPrefix</em></td>
			<td d__="">string</td>
			<td d__="">Similar to $dirPrefix when Typesetter is installed in a subdirectory.<br>
			Contains '/index.php' if URL rewriting (see Settings ⇒ Permalinks) is disabled or unavailable.</td>
		</tr>
		<tr>
			<td><em d__="">$page</em></td>
			<td d__="">object</td>
			<td d__="">See <a href="https://github.com/Typesetter/Typesetter/wiki/General-Dev-%E2%80%93-The-%24page-object">The $page object</a>
</td>
		</tr>
		<tr>
			<td><em d__="">$wbMessageBuffer</em></td>
			<td d__="">array</td>
			<td d__="">Array of messages to be shown in the yellow slide-down message bar.</td>
		</tr>
	</tbody>
</table>

              </div>

              <div id="wiki-footer" class="mt-5 Link--muted wiki-footer">
                <a class="d-block p-3 Link--muted text-center border border-dashed rounded-1" href="/Typesetter/Typesetter/wiki/_new?wiki%5Bname%5D=_Footer" d__="">
                  <svg class="octicon octicon-plus mr-1" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.75 2a.75.75 0 01.75.75V7h4.25a.75.75 0 110 1.5H8.5v4.25a.75.75 0 11-1.5 0V8.5H2.75a.75.75 0 010-1.5H7V2.75A.75.75 0 017.75 2z"></path></svg> Add a custom footer
</a>              </div>
          </div>
</div>