The term Virtual Host refers to the practice of running more than one web site (such as website1.com and website2.com) on a single machine.

### Create the Website Directory Under /var/www/html

    $ mkdir www.sandbox.com

### Config Template

    $ sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/www.sandbox.com.conf


### Configuration Example

    $ sudo vi /etc/apache2/sites-available/www.sandbox.com

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName sandbox.com
        ServerAlias www.sandbox.com

        DocumentRoot /var/www/html/www.sandbox.com

        <Directory />
            Options FollowSymLinks
            AllowOverride None
        </Directory>
        <Directory /var/www/html/www.sandbox.com>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Order allow,deny
            allow from all
        </Directory>

    </VirtualHost>


### Enable the Site

    $ sudo a2ensite www.sandbox.com
    $ sudo service apache2 reload
    $ sudo a2enmod rewrite
    $ sudo service apache2 restart

### Edit Windows Host File

> C:\Windows\System32\drivers\etc\hosts

    192.168.1.200 www.sandbox.com

### Test it

> http://www.sandbox.com


### [[Next >>|Mail]]
