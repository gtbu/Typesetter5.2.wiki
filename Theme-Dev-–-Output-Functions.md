<div data-view-component="true" class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">          <div id="wiki-body" class="gollum-markdown-content">
              <div class="markdown-body">
                <h1 d__="">
<a id="user-content-output-functions" class="anchor" href="#output-functions" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Output functions</h1>
<p d__="">Usually called from template.php</p>
<h3 d__="">
<a id="user-content-gethead" class="anchor" href="#gethead" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetHead()</h3>
<p d__="">Outputs CMS generated content for the page's &lt;head&gt; section, such as &lt;meta&gt; and &lt;link&gt; elements.
gpOutput::GetHead();</p>
<h3 d__="">
<a id="user-content-getadminlink" class="anchor" href="#getadminlink" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetAdminLink()</h3>
<p d__="">Outputs Site Map link, Login/Logout link, Powered By Link and the messages container.<br>
Optional parameter: <code>boolean</code>, <code>false</code> will suppress the output of messages. Use <code>echo GetMessages();</code> elsewhere in such cases! Defaults to <code>true</code>.<br>
Example: <code>gpOutput::GetAdminLink();</code></p>
<h3 d__="">
<a id="user-content-getsitemaplink" class="anchor" href="#getsitemaplink" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetSitemapLink()</h3>
<p d__="">Outputs the link to the Site Map page.<br>
Example: <code>gpOutput::GetSitemapLink();</code></p>
<h3 d__="">
<a id="user-content-getloginlink" class="anchor" href="#getloginlink" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetLoginLink()</h3>
<p d__="">Outputs only the login/logout link.<br>
Optional parameter: <code>boolean</code>, <code>true</code> will overrule the configuration setting 'Show Login Link'. Defaults to <code>false</code>.<br>
Example: <code>gpOutput::GetLoginLink();</code></p>
<h3 d__="">
<a id="user-content-getpoweredbylink" class="anchor" href="#getpoweredbylink" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetPoweredByLink()</h3>
<p d__="">Outputs only the 'Powered By' link on the home page.<br>
Optional parameter: <code>boolean</code>, <code>true</code> will output the links on all pages, not only the home page. Defaults to <code>false</code>.<br>
Example: <code>gpOutput::GetPoweredByLink(true);</code></p>
<h3 d__="">
<a id="user-content-getgadget" class="anchor" href="#getgadget" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>GetGadget()</h3>
<p d__="">Outputs a <a href="https://github.com/Typesetter/Typesetter/wiki/Content-Elements-%E2%80%93-Gadgets">Gadget</a>.<br>
Example: <code>gpOutput::GetGadget('Search');</code></p>
<h3 d__="">
<a id="user-content-get" class="anchor" href="#get" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Get()</h3>
<p d__="">A common, multi-purpose output function</p>
<p d__="">Example: <code>gpOutput::Get();</code><br>
This will output an 'empty' area. Use Layout Editor to insert arbitrary areas such as Extra Content, Menus or Gadgets here.</p>
<h4 d__="">
<a id="user-content-menus" class="anchor" href="#menus" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Menus</h4>
<p d__="">Example: <code>gpOutput::Get('Menu');</code><br>
Outputs the main menu but only its 1st level.</p>
<p d__="">Example: <code>gpOutput::Get('TopTwoMenu');</code><br>
Outputs a 2-level main menu.</p>
<p d__="">Example: <code>gpOutput::Get('FullMenu');</code><br>
Outputs a main menu with all existing sublevels.</p>
<p d__="">Example: <code>gpOutput::Get('ExpandMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('ExpandLastMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('SubMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('BottomTwoMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('MiddleSubMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('BottomSubMenu');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('Breadcrumbs');</code><br>
Description pending.</p>
<p d__="">Example: <code>gpOutput::Get('CustomMenu', 1, 4, 1, 1, 'm1');</code><br>
Description pending.</p>
<h4 d__="">
<a id="user-content-extra-content" class="anchor" href="#extra-content" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Extra Content</h4>
<p d__="">Example: <code>gpOutput::Get('Extra', 'Side_Menu');</code><br>
Outputs the 'Side Menu' extra content.</p>
<p d__="">…</p>

              </div>

              <div id="wiki-footer" class="mt-5 Link--muted wiki-footer">
                <a class="d-block p-3 Link--muted text-center border border-dashed rounded-1" href="/Typesetter/Typesetter/wiki/_new?wiki%5Bname%5D=_Footer" d__="">
                  <svg class="octicon octicon-plus mr-1" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.75 2a.75.75 0 01.75.75V7h4.25a.75.75 0 110 1.5H8.5v4.25a.75.75 0 11-1.5 0V8.5H2.75a.75.75 0 010-1.5H7V2.75A.75.75 0 017.75 2z"></path></svg> Add a custom footer
</a>              </div>
          </div>
</div>