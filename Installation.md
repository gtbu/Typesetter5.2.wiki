Installation on Apache

The easiest way ist to extract the downloaded zip (i.e. https://github.com/gtbu/Typesetter5.2/archive/refs/heads/master.zip) and copy it with Filezilla-portable into a subdirectory of the root of the webserver.

Other ways as copying the zip into a subdirectory and  extraction with "unzip and parameters" at ssh commandline can sometimes lead to a corrupted extraction (gunzip -r /foo/bar).

After extraction You can put a domain on the subdirectory and start the installation.

* A [Help-site for handling typesetter](http://www.derekswebdesign.com.au/Typesetter-CMS-FAQs)


***

Installation on Nginx

Nowadays many installations run with the nginx-Webserver (though Apache with the nginx-module-plugin is not much slower). With Nginx the **automatic generated** .htaccess - file (for Apache Webserver) has no effect. 
* For example at [Winginx](https://winginx.com/en/htaccess) is a online converter from htaccess to nginx.conf.

Some further explainations are at [Gist](https://gist.github.com/plentz/6737338) and at [Nginx](https://www.nginx.com/blog/converting-apache-to-nginx-rewrite-rules/).

***
