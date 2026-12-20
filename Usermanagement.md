During installation, a user with administrator rights is automatic created.

* New users are created via: 'Settings -> Permissions (now: Usermanagement) -> new user'.

* The permissions for pages and parts of the CMS are created simply by clicking on the green buttons.

* You can also set user permissions for a website (page)  while editing it, under Options -> Permissions (top-left corner of the page).

!![Typesetter5 - Usermanagement](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Cms/usermanagement.png)

You revoke the rights by clicking the buttons. For example, the green "User Management" button: the user no longer has the right to change other people's passwords.

### Multiuser
At the moment a logged-in user blocks the login of other users. 

If you add in gp_config.php (not recommended - just for testing!)
````
define('gp_lock_time', 0);
````
several users can login parallel. Problems arise if users work at the same page or in the pagemanager etc. 
* This will be a theme of Typesetter 5.3.4
