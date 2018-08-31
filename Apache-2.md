## Installation 

    $ sudo apt-get install apache2
 
## Config Template

    $ sudo touch /etc/apache2/sites-available/groovey.conf


## Configuration Example

    $ sudo vi /etc/apache2/sites-available/groovey.conf

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName groovey.dev
        ServerAlias www.groovey.dev

        DocumentRoot /var/www/html/Groovey

        <Directory />
            Options FollowSymLinks
            AllowOverride None
        </Directory>
        <Directory /var/www/html/Groovey>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Order allow,deny
            allow from all
        </Directory>

    </VirtualHost>


## Enable Site

    $ sudo a2enmod rewrite    
    $ sudo a2enmod expires
    $ sudo a2enmod headers
    $ sudo a2enmod ssl
 
    $ sudo a2ensite groovey
    $ sudo service apache2 reload
    

## Edit Windows Host File

> C:\Windows\System32\drivers\etc\hosts

    192.168.1.200 groovey.dev

## Test it

> http://groovey.dev
