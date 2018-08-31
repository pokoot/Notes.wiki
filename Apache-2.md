## Installation 

    $ sudo apt-get install apache2
 
## Config Template

    $ sudo touch /etc/apache2/sites-available/groovey.conf


## Configuration Example

    $ sudo vi /etc/apache2/sites-available/groovey.conf

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName groovey.test
        ServerAlias www.groovey.test

        DocumentRoot /var/www/html/Groovey/public
  
        <Directory /var/www/html/Groovey/public>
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

    192.168.1.100 groovey.test

## Test it

> http://groovey.test
