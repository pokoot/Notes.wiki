The Tools of the Modern Web Developer.


### PHP Info

    $ rm /var/www/html/index.html

    $ cat >> phpinfo.php
    <?php phpinfo();

> Control C to finish

### Phi.ini

Change both `php.ini` for `CLI` and `APACHE`

    $ sudo vi /etc/php5/apache2/php.ini  

    error_reporting= E_ALL | E_STRICT
    display_errors = On
    log_errors = on
    log_errors_max_len = 0
    error_log = /tmp/php_apache_error.log


    $ sudo vi /etc/php5/cli/php.ini  

    error_reporting= E_ALL | E_STRICT
    display_errors = On
    log_errors = on
    log_errors_max_len = 0
    error_log = /tmp/php_cli_error.log



### Dependecies

    $ sudo apt-get install g++
    $ sudo apt-get install curl
    $ sudo apt-get install libssl-dev
    $ sudo apt-get install apache2-utils
    $ sudo apt-get install make
    $ sudo apt-get install ruby
    $ sudo apt-get install whois
    $ sudo apt-get install traceroute
    $ sudo apt-get install nslookup
    $ sudo apt-get install php-pear
    $ sudo apt-get install php5-curl


### Composer - Installer

> http://getcomposer.org

    $ cd /var/www/html && mkdir composer
    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

    $ composer


### Composer - Iniscan

    $ cd ~ && composer global require "psecio/iniscan=dev-master"

    $ iniscan scan --path=/etc/php5/cli/php.ini
    $ iniscan scan --path=/etc/php5/apache2/php.ini

### Code Sniffer

> http://pear.php.net/package/PHP_CodeSniffer/

    $ sudo pear install PHP_CodeSniffer

    $ phpcs test.php
    $ phpcs --standard=psr test.php
    $ phpcs --standard=psr1 test.php
    $ phpcs --standard=psr2 test.php


### PHPCS Fixer

> https://github.com/fabpot/PHP-CS-Fixer

    $ sudo curl http://cs.sensiolabs.org/get/php-cs-fixer.phar -o /usr/local/bin/phpcs-fixer 
    $ sudo chmod 775 /usr/local/bin/phpcs-fixer

    $ phpcs-fixer fix test.php

### PSR (Broken Repo?)

> https://github.com/klaussilveira/phpcs-psr

    $ cd /usr/share/php/PHP/CodeSniffer/Standards
    $ sudo git clone https://github.com/klaussilveira/phpcs-psr PSR
    $ sudo phpcs --config-set default_standard PSR

### PHPunit

> http://phpunit.de

    $ wget https://phar.phpunit.de/phpunit.phar
    $ chmod +x phpunit.phar
    $ sudo mv phpunit.phar /usr/local/bin/phpunit

    $ phpunit


### Node.JS

> http://nodejs.org

    $ cd /var/www/html
    $ git clone git://github.com/ry/node.git
    $ cd node
    $ ./configure
    $ sudo make
    $ sudo make install
    $ sudo make doc
    $ sudo rm -Rf /var/www/node

    $ node -v


### NPM Packages

> https://npmjs.org/

    $ sudo npm install forever -g
    $ sudo npm install jshint  -g
    $ sudo npm install csslint -g
    $ sudo npm install html-inspector -g
    $ sudo npm install bower -g
    $ sudo npm install grunt-cli -g
    $ sudo npm install less -g

    $ sudo npm install yo -g
    $ sudo npm install generator-webapp -g
    $ sudo npm install generator-angular -g


### Gems

    $ sudo gem install sass
    $ sudo gem install compass
 
### MongoDB

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    $ sudo echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
    $ sudo apt-get update
    $ sudo apt-get install mongodb-org

Starting Mongo DB 
$ sudo mongod --smallfiles  

Common mongodb commands
$ sudo service mongod start
$ sudo service mongod stop
$ sudo service mongod restart

Log File location 
/var/log/mongodb/mongod.log    
    

   

   