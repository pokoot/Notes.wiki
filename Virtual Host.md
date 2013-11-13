The term Virtual Host refers to the practice of running more than one web site (such as website1.com and website2.com) on a single machine.

### Config Template

    $ sudo cp /etc/apache2/sites-available/default /etc/apache2/sites-available/sample.com



### Configuration Example

    $ sudo vi /etc/apache2/sites-available/sample.com

> Add these values

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName sample.com
        ServerAlias www.sample.com

        DocumentRoot /var/www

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
