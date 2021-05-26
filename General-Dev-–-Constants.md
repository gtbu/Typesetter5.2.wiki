<div id="wiki-content" class="mt-4">
      <div data-view-component="true" class="gutter-condensed gutter-lg flex-column flex-md-row d-flex">

  <div data-view-component="true" class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">          <div id="wiki-body" class="gollum-markdown-content">
              <div class="markdown-body">
                <table role="table">
	<thead>
		<tr>
			<th scope="col" d__="">Constant Name</th>
			<th scope="col" d__="">Type</th>
			<th scope="col" d__="">Defined&nbsp;in</th>
			<th scope="col" d__="">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><em d__="">addon_browse_path</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">Used for remote processes.</td>
		</tr>
		<tr>
			<td><em d__="">CMS_NAME</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">Defaults to 'Typesetter'.</td>
		</tr>
		<tr>
			<td><em d__="">CMS_DOMAIN</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">Web address (URL) of Typesetter CMS.<br>
			Defaults to 'https://www.typesettercms.com'</td>
		</tr>
		<tr>
			<td><em d__="">CMS_READABLE_DOMAIN</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">Defaults to 'TypesetterCMS.com'</td>
		</tr>
		<tr>
			<td><em d__="">create_css_sourcemaps</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>true</em> to create Scss and LESS source maps. Defaults to <em>undefined</em>
</td>
		</tr>
		<tr>
			<td><em d__="">debug_path</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">Used for remote JavaScript debugging</td>
		</tr>
		<tr>
			<td><em d__="">gpdebug</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>true</em> will make Typesetter 'verbose' about PHP errors, warnings and notices – recommended while developing addons or themes. Defaults to <em>false</em>.</td>
		</tr>
		<tr>
			<td><em d__="">gpdebugjs</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">For sole JavaScript debugging. Defaults to the value of gpdebug.</td>
		</tr>
		<tr>
			<td><em d__="">gpversion</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">CMS version number, e.g. '5.0.3'</td>
		</tr>
		<tr>
			<td><em d__="">gp_backup_limit</em></td>
			<td d__="">integer</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Maximum number of page revisions stored in the Revision History. Defaults to 30</td>
		</tr>
		<tr>
			<td><em d__="">gp_browser_auth</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Adds security by requiring a static browser identity for user sessions. <em>true</em> may cause login issues. Defaults to <em>false</em> since Typesetter 2.3.2</td>
		</tr>
		<tr>
			<td><em d__="">gp_chmod_dir</em></td>
			<td d__="">integer</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Data folder permissions. Defaults to 0755</td>
		</tr>
		<tr>
			<td><em d__="">gp_chmod_file</em></td>
			<td d__="">integer</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Data file permissions. Defaults to 0666</td>
		</tr>
		<tr>
			<td><em d__="">gp_cookie_cmd</em></td>
			<td>&nbsp;</td>
			<td d__="">/include/common.php,<br>
			/include/image.php</td>
			<td d__="">
<em>true</em> required for receiving arguments from JavaScript without using variables in the $_GET request.</td>
		</tr>
		<tr>
			<td><em d__="">gp_default_theme</em></td>
			<td d__="">string</td>
			<td d__="">/gpconfig.php,<br>
			/include/common.php</td>
			<td d__="">Fallback theme if user theme becomes unavailable.<br>
			Defaults to 'Bootstrap4/footer'</td>
		</tr>
		<tr>
			<td><em d__="">gp_has_lock</em></td>
			<td d__="">boolean</td>
			<td d__="">/include/tool/Files.php</td>
			<td d__="">File lock status.</td>
		</tr>
		<tr>
			<td><em d__="">gp_index_filenames</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Defaults to <em>true</em>
</td>
		</tr>
		<tr>
			<td><em d__="">gp_lock_time</em></td>
			<td d__="">integer</td>
			<td d__="">/include/tool/Session.php</td>
			<td d__="">Admin lock time. Defaults to 900 (seconds = 15 minutes).</td>
		</tr>
		<tr>
			<td><em d__="">gp_max_menu_level</em></td>
			<td d__="">integer</td>
			<td d__="">/include/admin/Menu.php</td>
			<td d__="">Maximum menu hierarchy level. Defaults to 6</td>
		</tr>
		<tr>
			<td><em d__="">gp_nonce_algo</em></td>
			<td d__="">string</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Defaults to 'sha512'</td>
		</tr>
		<tr>
			<td><em d__="">gp_random</em></td>
			<td d__="">string</td>
			<td d__="">/include/common.php</td>
			<td d__="">A random alphanumerical string (40 characters)</td>
		</tr>
		<tr>
			<td><em d__="">gp_remote_plugins,<br>
			gp_remote_themes,<br>
			gp_remote_update</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>false</em> disables installation/updates of remote addons, themes and CMS core.</td>
		</tr>
		<tr>
			<td><em d__="">gp_restrict_uploads</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>true</em> to prevent uploadiong of potentially dangerous files (e.g. *.php). Defaults to <em>true</em>
</td>
		</tr>
		<tr>
			<td><em d__="">gp_require_encrypt</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">If defined <em>true</em> unencrypted login attempts will fail.<br>
			Defaults to <em>false.</em>
</td>
		</tr>
		<tr>
			<td><em d__="">gp_unique_addons</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>true</em> displays only the latest version of an addon (plugin or theme). Defaults to <em>false</em>
</td>
		</tr>
		<tr>
			<td><em d__="">gp_safe_mode</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">
<em>true</em> will prevent loading of addons. Defaults to <em>false</em>
</td>
		</tr>
		<tr>
			<td><em d__="">gp_session_cookie</em></td>
			<td d__="">string</td>
			<td d__="">/include/tool/Session.php, /include/install/Tools.php</td>
			<td d__="">Session Cookie name</td>
		</tr>
		<tr>
			<td><em d__="">gp_start_time</em></td>
			<td d__="">integer</td>
			<td d__="">/include/main.php</td>
			<td d__="">Required for performance measurement.</td>
		</tr>
		<tr>
			<td><em d__="">is_running</em></td>
			<td d__="">boolean</td>
			<td d__="">/include/main.php,<br>
			/install/update.php,<br>
			/include/image.php</td>
			<td d__="">If not defined <em>true</em> most CMS scripts will instantly exit</td>
		</tr>
		<tr>
			<td><em d__="">load_css_in_body</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">If defined <em>true</em>, css stylesheets will only be loaded at the end of the &lt;body&gt; tag. Defaults to <em>undefined</em>
</td>
		</tr>
		<tr>
			<td><em d__="">notify_deprecated</em></td>
			<td d__="">boolean</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Show notifications of deprecated addons. Defaults to <em>true</em>
</td>
		</tr>
		<tr>
			<td><em d__="">service_provider_id</em></td>
			<td d__="">string</td>
			<td d__="">/gpconfig.php</td>
			<td d__="">Add your service provider id for tracking and to increase service provider activity level. Defaults to <em>false</em>.</td>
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

    <div data-view-component="true" class="flex-shrink-0 col-12 col-md-3">          <div class="wiki-rightbar">
            <div id="wiki-pages-box" class="mb-4 wiki-pages-box js-wiki-pages-box" role="navigation">
              
<div class="Box Box--condensed color-shadow-small">
  <div class="Box-header js-wiki-toggle-collapse" style="cursor: pointer">
    <h3 class="Box-title" d__="">
      <svg class="octicon octicon-triangle-down js-wiki-sidebar-toggle-display" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="M4.427 7.427l3.396 3.396a.25.25 0 00.354 0l3.396-3.396A.25.25 0 0011.396 7H4.604a.25.25 0 00-.177.427z"></path></svg>
      <svg class="octicon octicon-triangle-right js-wiki-sidebar-toggle-display d-none" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="M6.427 4.427l3.396 3.396a.25.25 0 010 .354l-3.396 3.396A.25.25 0 016 11.396V4.604a.25.25 0 01.427-.177z"></path></svg>
      Pages <span title="12" data-view-component="true" class="Counter Counter--primary">12</span>
    </h3>
  </div>
  <div class=" js-wiki-sidebar-toggle-display">
    <div class="filter-bar">
      <input type="text" id="wiki-pages-filter" class="form-control input-sm input-block js-filterable-field" placeholder="Find a Page…" aria-label="Find a Page…" autocomplete="off">
    </div>

    <ul class="m-0 p-0 list-style-none" data-filterable-for="wiki-pages-filter" data-filterable-type="substring" data-pjax="">
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki">Home</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-1st-Steps">Addon Dev – 1st Steps</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Addon.ini">Addon Dev – Addon.ini</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Hooks">Addon Dev – Hooks</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Addon-Dev-%E2%80%93-Plugin-Pages">Addon Dev – Plugin Pages</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Content-Elements-%E2%80%93-Gadgets">Content Elements – Gadgets</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/General-Dev-%E2%80%93-Constants">General Dev – Constants</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/General-Dev-%E2%80%93-The-$page-object">General Dev – The $page object</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/General-Dev-%E2%80%93-Variables">General Dev – Variables</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Theme-Dev-%E2%80%93-Layouts">Theme Dev – Layouts</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Theme-Dev-%E2%80%93-Output-Functions">Theme Dev – Output Functions</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/Typesetter/Typesetter/wiki/Typesetter-%E2%80%93-What%E2%80%99s-New-in-5.2">Typesetter – What’s New in 5.2</a></strong>
        </li>
    </ul>
  </div>
</div>

            </div>

              <div class="mb-4">
                <a class="d-block p-3 Link--muted text-center border border-dashed rounded-1" href="/Typesetter/Typesetter/wiki/_new?wiki%5Bname%5D=_Sidebar" d__="">
                  <svg class="octicon octicon-plus mr-1" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.75 2a.75.75 0 01.75.75V7h4.25a.75.75 0 110 1.5H8.5v4.25a.75.75 0 11-1.5 0V8.5H2.75a.75.75 0 010-1.5H7V2.75A.75.75 0 017.75 2z"></path></svg> Add a custom sidebar
</a>              </div>

            <h5 class="mt-0 mb-2" d__="">Clone this wiki locally</h5>
            <div class="width-full input-group">
              <input id="wiki-clone-url" type="text" data-autoselect="" class="form-control input-sm text-small color-text-secondary input-monospace" aria-label="Clone URL for this wiki" value="https://github.com/Typesetter/Typesetter.wiki.git" readonly="">
              <span class="input-group-button">
                <clipboard-copy for="wiki-clone-url" aria-label="Copy to clipboard" class="btn btn-sm zeroclipboard-button" tabindex="0" role="button">
                  <svg aria-hidden="true" viewBox="0 0 16 16" version="1.1" data-view-component="true" height="16" width="16" class="octicon octicon-clippy">
    <path fill-rule="evenodd" d="M5.75 1a.75.75 0 00-.75.75v3c0 .414.336.75.75.75h4.5a.75.75 0 00.75-.75v-3a.75.75 0 00-.75-.75h-4.5zm.75 3V2.5h3V4h-3zm-2.874-.467a.75.75 0 00-.752-1.298A1.75 1.75 0 002 3.75v9.5c0 .966.784 1.75 1.75 1.75h8.5A1.75 1.75 0 0014 13.25v-9.5a1.75 1.75 0 00-.874-1.515.75.75 0 10-.752 1.298.25.25 0 01.126.217v9.5a.25.25 0 01-.25.25h-8.5a.25.25 0 01-.25-.25v-9.5a.25.25 0 01.126-.217z"></path>
</svg>
                </clipboard-copy>
              </span>
            </div>
          </div>
</div>
</div>    <div></div></div>