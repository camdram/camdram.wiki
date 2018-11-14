These docs are designed for Debian-based Linux distributions (e.g. Ubuntu). The steps for other distros should be similar (feel free to edit this page or create a new wiki page with any differences).

### Install Apache
If it isn't already installed, install Apache2 from your package manager:

    sudo apt-get install apache2 libapache2-mod-php

You may also need to enable mod_headers if it isn't already enabled:

    sudo a2enmod headers

### Set up file permissions
The contents of app/cache, app/logs, app/data and web/media must be set up such that both Apache and your login user have write access to files created there. The recommended way to do this is by installing setfacl

    sudo apt-get install acl

You can then assign ACL rights to both the Apache user and your login user using the following commands:

    APACHEUSER=`ps aux | grep -E '[a]pache|[h]ttpd|[_]www|[w]ww-data' | grep -v root | head -1 | cut -d\  -f1`
    sudo setfacl -R -m u:"$APACHEUSER":rwX -m u:`whoami`:rwX app/cache app/logs app/data web/media
    sudo setfacl -dR -m u:"$APACHEUSER":rwX -m u:`whoami`:rwX app/cache app/logs app/data web/media

Other ways of achieving this are detailed in the setup guide in the Symfony docs (http://symfony.com/doc/3.4/setup/file_permissions.html).

If you have previously been running Camdram using PHP's built-in web server, you should clear the cache at this point:

    php app/console cache:clear

### Set up virtual host

Create the file /etc/apache2/sites-available/camdram.conf (you will need to be root, e.g. run `sudoedit /etc/apache2/sites-available/camdram`) with the following contents (changing the two paths as appropriate)

    <VirtualHost *:80>
            DocumentRoot /home/john/camdram/web #Change to the 'web' subdirectory of your checkout
            ServerName local.camdram.net

            <Directory /home/john/camdram> #Change to the root of your checkout
                    Options Indexes FollowSymLinks MultiViews
                    AllowOverride All
                    Order allow,deny
                    allow from all
            </Directory>
    </VirtualHost>

Enable this new virtual host and tell Apache to reload its settings:

    sudo a2ensite camdram
    sudo service apache2 reload

Add the following line to /etc/hosts (again you need to edit it as root using e.g. `sudoedit /etc/hosts`) to tell your computer to point the hostname local.camdram.net to your computer:

    127.0.0.1   local.camdram.net

You should now be able to access camdram at http://local.camdram.net/app_dev.php.