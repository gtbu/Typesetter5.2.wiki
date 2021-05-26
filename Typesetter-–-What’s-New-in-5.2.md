<div data-view-component="true" class="flex-shrink-0 col-12 col-md-9 mb-4 mb-md-0">          <div id="wiki-body" class="gollum-markdown-content">
              <div class="markdown-body">
                <h2 d__="">
<a id="user-content-new-system-requirements" class="anchor" href="#new-system-requirements" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>New System Requirements</h2>
<p d__=""><strong>PHP 5.6 - 7.4:</strong> Typesetter 5.2 officially requires at least PHP 5.6 and has been tested up to PHP 7.4. PHP 5.3 to 5.5 are no longer supported.</p>
<h2 d__="">
<a id="user-content-new-default-theme" class="anchor" href="#new-default-theme" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>New Default Theme</h2>
<p d__="">We moved from Bootswatch to an almost unaltered Bootstrap 4 implementation. So the new default theme is 'Bootstrap 4' with the 'footer' layout. This theme ist the first one to utilize the new 'Customizer' feature, which you will find in the Layout Editor. Customizer lets you make a lot of changes in the design – like setting your brand logo, fonts, colors and menu styles – without knowing CSS/Scss or touching template.php. Customizer and the CSS Editor work together and you can still use most of Bootstrap's Scss variables and add your own rulesets.</p>
<h2 d__="">
<a id="user-content-thirdparty-components-and-libraries" class="anchor" href="#thirdparty-components-and-libraries" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Thirdparty Components and Libraries</h2>
<ul>
<li d__="">Bootstrap 4: Typesetter now adds support for Bootstrap 4.4.1 and ships the new 'Bootswatch 4 Scss' theme set. There is also a new Bootstrap 4 preset loadable for 'Available Classes'. But no worries, Bootstrap 3 and all its Bootswatch themes are still there.</li>
<li d__="">elFinder 2.1.50: Our file manager was updated to the most recent version and comes with a fresh new look and some interesting new features. E.g. see <a href="https://www.typesettercms.com/Blog/elFinder_2.1.50_in_Upcoming_Release" rel="nofollow">here</a>
</li>
<li d__="">CK Editor 4.13: We now use the most recent version from the CK Editor 4 branch.</li>
<li d__="">jQuery 2.2.4: We would have even chosen jQuery 3, but Bootstrap 3 doesn't play along.</li>
<li d__="">Less.php 1.8.1: With the newest version of our LESS CSS compiler we gain some performance boost and support for less 2.5.3</li>
<li d__="">ScssPhp 1.2.1: Version 1.2.1 comes with better support for recent development of the the Scss language.</li>
<li d__="">Colorbox 1.6.4: Merely an update to the latest version but we also added a modern Colorbox style called 'Minimalistic'</li>
<li d__="">PHPmailer 5.2.27: Fixes a security issue.</li>
<li d__="">reCaptcha 1.2.4: Fixes verification error / 'invalid JSON' issue.</li>
</ul>
<h2 d__="">
<a id="user-content-security" class="anchor" href="#security" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Security</h2>
<ul>
<li d__="">SVG upload: SVG file upload is now prevented by default but can be activated during setup or via configuration. Admin 'accepts' a security warning about possible malicious scripting in SVGs from untrusted sources.</li>
</ul>
<h2 d__="">
<a id="user-content-css-compilation" class="anchor" href="#css-compilation" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>CSS Compilation</h2>
<ul>
<li d__="">LESS and SCSS compilers now generate compressed CSS.</li>
</ul>
<h2 d__="">
<a id="user-content-configuration-options" class="anchor" href="#configuration-options" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Configuration Options</h2>
<ul>
<li d__="">minify JS: Combined JavaScript can now be minified.</li>
<li d__="">allow SVG upload (as noted above)</li>
<li d__="">Hide Admin UI: set viewport with threshold and keyboard shortcut (see below)</li>
</ul>
<h2 d__="">
<a id="user-content-admin-user-interface-and-editing" class="anchor" href="#admin-user-interface-and-editing" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Admin User Interface and Editing</h2>
<ul>
<li d__="">Admin Panel (AKA top bar): we re-arranged some items here to save more space, e.g. for links added by plugins.</li>
<li d__="">Page Revision History: page revisions moved from the former modal box to a sidebar (similar to Layout Editor) which makes preview and restoration more convenient.</li>
<li d__="">Notifications: Contrary to messages (the yellow bar) which rather show immediate feedback, the new notificaton system shows things that an administrator should pay attention to sooner or later, such as working drafts, pages set to 'visibility: private', available updates and debugging warnings. Notifications persist unless their issues are solved but can be muted.</li>
<li d__="">Section Attributes: Attribute value fields now grow multi-line if required. Available Classes now use a more compact representation and tooltips for descriptions.</li>
<li d__="">CK Editor skin and built-in plugins: We now use the more modern, monochromatic 'moono-lisa' skin. The Source code dialog now features CodeMirror with syntax highlighting and pretty printing.</li>
<li d__="">Image sections now have an 'Alternative Text' input field.</li>
<li d__="">Gallery Editor: gallery style variants can now be choosen via icons instead of dropdowns.</li>
<li d__="">The 'Plugins » Available' list (merely for developer installations) will now be sorted alphanmerical.</li>
<li d__="">Manage sections: Admin actions in (now called) 'Sections' editor mode will be saved immediately. Internal data changes like wrapper collapse state and changes to color and text labels will not cause a new working draft of the page anyomre.</li>
<li d__="">Manage sections: [Ctrl] + click bypasses the 'Are you sure you want to … ?' dialog and immediately removes sections.</li>
<li d__="">New Sections: with several plugins installed, the new sections list may grow huge. Once more than 8 section types are available, Typesetter will split them into accordion items ('Default' and 'Plugins'). Future plugins can define their own accordion items.</li>
<li d__="">Layout Editor can now handle themes that use vh units and flexbox on the html and body elements.</li>
<li d__="">If a theme supports the new 'Customizer', it will show up in the Code Editor area as a first tab. Customizer makes basic design changes much easier than using the CSS/Scss editor.</li>
<li d__="">Hide the Admin UI: All administration user interface elements, such as the admin menu, the top bar, open messages, modal boxes, the editor area and all editing overlays will be hidden automatically as soon as the viewport width falls below a certain threshold (992px by default). This enables a better assessment of the page as it is shown to normal visitors, especially on mobile devices. Additionally the admin ui can always be hidden / shown by clicking the new icon in the top-left corner of the viewport, or by pressing the keyboard shortcut [Ctrl] + [H]. The auto-hide threshold as well as the keyboard shortcut can be customized via Configuration -&gt; Settings -&gt; Hide Admin UI.</li>
<li d__="">Messages: the yellow message bar is now responsive which means that it remains visible and closable in narrow viewports. If you are logged in, it can even be resized so that e.g. longer debug messages can be displayed better. There is also a 'copy to clipboard' icon, which comes in handy for longer error/debug messages and support.</li>
</ul>
<h2 d__="">
<a id="user-content-supported-languages" class="anchor" href="#supported-languages" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Supported Languages</h2>
<ul>
<li d__="">Thanks to GitHub user sveinki, Typsesetter now also speaks Icelandic.</li>
<li d__="">There are also many improvements to already existing translations.</li>
</ul>
<h2 d__="">
<a id="user-content-extra-content" class="anchor" href="#extra-content" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Extra Content</h2>
<ul>
<li d__="">Extra Content Areas visibility can now be set, globally or per page.</li>
<li d__="">Working Drafts of Extra Content Areas can now be dismissed before being published.</li>
</ul>
<h2 d__="">
<a id="user-content-default-gadgets" class="anchor" href="#default-gadgets" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Default Gadgets</h2>
<ul>
<li d__="">We added a new 'Login Link' Gadget that you can place anywhere in the layout, content or even menus (via File Include/Extra Content). This login link will appear regardless of the 'Show Login Link' configuration setting. Remove it via Layout Editor if your theme uses gpOutput::GetAllGadgets().</li>
</ul>
<h2 d__="">
<a id="user-content-development" class="anchor" href="#development" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Development</h2>
<ul>
<li d__="">General note: We made quite a lot of changes, even architectural ones, but with backward compatibility in mind. If your custom code is broken using Typesetter 5.2, we will most likely be able to assist you via GitHub issues or the forum on TypesetterCMS.com</li>
<li d__="">Supported PHP versions: Typesetter dropped support for PHP 5.3 to 5.5 and added support for PHP up to version 7.4.</li>
<li d__="">CSS helper classes: In addition to body.gpAdmin we now have html.gpEditing (when editor is open) html.isPrivate (on private pages) and html.gpAdmin (for consistency).</li>
<li d__="">Popper.js, the JS positioning library behind Bootstrap tooltips is now also available outside of Bootstrap themes as loadable component.</li>
<li d__="">We added 'bootstrap-colorpicker' as loadable component. Despite its name it doesn't actually depend on Bootstrap (deps have been removed). 'bootstrap-colorpicker' can add a small color picker to any input field.</li>
<li d__="">We added 'jquery-touch' as loadable component. This rather small library can handle most commonly used touch/tab, swipe and pinch gestures.
\gp\tool::LoadComponents('popper'); Popper.js will be loaded by default when you are logged in.</li>
<li d__="">LoadComponents: \gp\tool::LoadComponents() is now more robust and also accepts CSV strings with spaces, and arrays.</li>
<li d__="">Error management: Catching and reporting of fatal errors was improved for better debugging and stability.</li>
<li d__="">CSS source mapping for LESS and Scss: We added the configuration constant 'create_css_sourcemaps' to gpconfig.php for better CSS debugging during theme (or plugin) development. Note: When set to true, CSS combination is prevented, regardless of whether it is activated via configuration.</li>
<li d__="">JavaScript events: Besides 'SectionAdded', 'SectionRemoved' and 'SectionSorted' there is now a 'SectionCopied' JS event. Typesetter now also fires a 'section_options:closed' event (we already had 'section_options:loaded' before). Furthermore, there is now 'editor:loaded' which is triggered everytime a section editor is loaded or re-activated. This event contains additional data of the loaded editor and corresponding section.</li>
</ul>
<h2 d__="">
<a id="user-content-theme-development" class="anchor" href="#theme-development" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Theme development</h2>
<ul>
<li d__="">Bootstrap based themes shipping with Typesetter now have a new Addon.ini section called 'FrontEndFramework' wich declares Bootstrap and version used by the theme. This makes server-side framework detection possible and allows plugins to adapt their output accordingly. Although it's not mandatory, please consider adding this information to all new themes, even if they use other frameworks like Foundation, Materialize, you name it.</li>
<li d__="">we may now call gpOutput::GetSitemapLink(), gpOutput::GetLoginLink() and gpOutput::GetPoweredByLink() separately. The latter accepts an optional ´true´ parameter that makes the 'powered by' link show on all pages. The output of gpOutput::GetAdminLink() remains the same as in earlier versions.</li>
</ul>
<h2 d__="">
<a id="user-content-new-plugin-hooks" class="anchor" href="#new-plugin-hooks" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>New Plugin Hooks</h2>
<ul>
<li d__="">'AdminLinkLabel' filter hook allows better plugin internationalization.</li>
<li d__="">'AvailableClasses' filter hook can be used to dynamically manipulate the Available Classes array.</li>
<li d__="">'Notifications' filter hook can be used to manipulate Notifications before they are displayed.</li>
<li d__="">'ReplaceContentVars' is a new filter hook to manage content variables to be replaced in output, such as $myName (in content) =&gt; John Doe (in output).</li>
<li d__="">'SimilarTitles' filter hook to manipulate similar page links shown on the 'Missing' (Error 404) page and used for automatic redirection</li>
<li d__="">In addition to the 'GetAdminLink' action hook there are now similar hooks 'GetSitemapLink', 'GetLoginLink' and 'GetPoweredByLink'</li>
</ul>
<h2 d__="">
<a id="user-content-bug-fixes" class="anchor" href="#bug-fixes" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Bug Fixes</h2>
<ul>
<li d__="">Section Clipboard now also works with nested content structures of any depht.</li>
<li d__="">Forgotten password: New password sent via e-mail now also works with 'password_hash' algorithm.</li>
<li d__="">Change password: Now also works with 'password_hash' algorithm.</li>
<li d__="">Fix page corruption with too many sections: With lots of sections, posting discrete values came to its limits (depending on server config) and saving a page failed. We now post all in a single JSON value, which is safe.</li>
<li d__="">Multiple section operations in quick succession: It now shouldn't be possible anymore to cause 'Not a Draft' and 'Invalid Section Number" errors (fingers crossed ;).</li>
</ul>
<h2 d__="">
<a id="user-content-new-bugs" class="anchor" href="#new-bugs" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>New Bugs</h2>
<ul>
<li d__="">Although we worked hard to fix them all, there may still be new bugs. Please feel free to report them on <a href="https://github.com/Typesetter/Typesetter/issues">https://github.com/Typesetter/Typesetter/issues</a> or in the <a href="https://www.typesettercms.com/Forum" rel="nofollow">forum on TypesetterCMS.com</a>
</li>
</ul>
<h2 d__="">
<a id="user-content-thanks" class="anchor" href="#thanks" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.775 3.275a.75.75 0 001.06 1.06l1.25-1.25a2 2 0 112.83 2.83l-2.5 2.5a2 2 0 01-2.83 0 .75.75 0 00-1.06 1.06 3.5 3.5 0 004.95 0l2.5-2.5a3.5 3.5 0 00-4.95-4.95l-1.25 1.25zm-4.69 9.64a2 2 0 010-2.83l2.5-2.5a2 2 0 012.83 0 .75.75 0 001.06-1.06 3.5 3.5 0 00-4.95 0l-2.5 2.5a3.5 3.5 0 004.95 4.95l1.25-1.25a.75.75 0 00-1.06-1.06l-1.25 1.25a2 2 0 01-2.83 0z"></path></svg></a>Thanks</h2>
<p d__="">Many thanks to all beta testers and contributors who made this new version possible. Especially mahotilo, sestowner, gtbu, a2exfr and some others.</p>

              </div>

              <div id="wiki-footer" class="mt-5 Link--muted wiki-footer">
                <a class="d-block p-3 Link--muted text-center border border-dashed rounded-1" href="/Typesetter/Typesetter/wiki/_new?wiki%5Bname%5D=_Footer" d__="">
                  <svg class="octicon octicon-plus mr-1" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M7.75 2a.75.75 0 01.75.75V7h4.25a.75.75 0 110 1.5H8.5v4.25a.75.75 0 11-1.5 0V8.5H2.75a.75.75 0 010-1.5H7V2.75A.75.75 0 017.75 2z"></path></svg> Add a custom footer
</a>              </div>
          </div>
</div>