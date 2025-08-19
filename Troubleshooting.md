An [installation](https://github.com/gtbu/Typesetter5.2/wiki/Installation) can fail for several reasons.

1. Incorrect file transfer: Many FTP clients have problems with certain files (i propose Filezilla-Portable).
2. Unzipping with Unix Unzip often has problems with the deep file structures of the include directory and with certain file types. The directories should have a right of 755 and the files 644.
3. Some low-cost providers only allow a limited number of nodes (e.g. a maximum of 250,000 files and directories).
4. [Apache](https://github.com/gtbu/Typesetter5.2/wiki/Apache-and-Nginx) must have certain extensions like Zip and GD.
4. A firewall with very strict OWASP rules can lead to malfunctions (also, for example, with Mediwiki).
5. A JavaScript blocker in the browser will at least limit the Check Editor's functions.

If you're [updating](https://github.com/gtbu/Typesetter5.2/wiki/Updating-from-old-versions) from an older version of Gpeasy, you should at least first update to Typesetter 5.1 in this repo (after backing up, first replace the entire include directory and gpconfig.php, and enable the [debugger](https://github.com/gtbu/Typesetter5.2/wiki/Debugging) in gpconfig.php. Then check the paths to see if an ancient plugin is crashing (php deprecations in php5 are errors in php7!).

* Before posting an issue, Copilot or similar may also be able to comment on such general problems.

