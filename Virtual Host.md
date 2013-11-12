The term Virtual Host refers to the practice of running more than one web site (such as website1.com and website2.com) on a single machine.

### Config Template

    $ sudo cp /etc/apache2/sites-available/default /etc/apache2/sites-available/sample.com



### Configuration Example


    <VirtualHost *:80>
            ServerAdmin webmaster@localhost
            ServerName sample.com
            ServerAlias www.sample.com

            DocumentRoot /var/www/sample.com
            <Directory />
                    Options FollowSymLinks
                    AllowOverride None
            </Directory>
            <Directory /var/www/>
                    Options Indexes FollowSymLinks MultiViews
                    AllowOverride None
                    Order allow,deny
                    allow from all
            </Directory>

            ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
            <Directory "/usr/lib/cgi-bin">
                    AllowOverride None
                    Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                    Order allow,deny
                    Allow from all
            </Directory>

            ErrorLog ${APACHE_LOG_DIR}/error.log

            # Possible values include: debug, info, notice, warn, error, crit,
            # alert, emerg.
            LogLevel warn

            CustomLog ${APACHE_LOG_DIR}/access.log combined

        Alias /doc/ "/usr/share/doc/"
        <Directory "/usr/share/doc/">
            Options Indexes MultiViews FollowSymLinks
            AllowOverride None
            Order deny,allow
            Deny from all
            Allow from 127.0.0.0/255.0.0.0 ::1/128
        </Directory>

    </VirtualHost>

### Edit httpd.conf

    ServerName sandbox


### Enable the Site

    sudo a2ensite sample.com
    sudo a2enmod rewrite

### Restart Apache

    sudo service apache2 restart

###  Edit Windows Host File

> C:\Windows\System32\drivers\etc\hosts

    192.168.1.200 www.sample.com
