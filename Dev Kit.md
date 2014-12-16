## Common Depedencies

    $ sudo apt-get install php5-mcrypt
    $ sudo apt-get install php5-mysql
    

## Composer

    $ cd /tmp
    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

    $ composer

## Iniscan

    $ cd ~ && composer global require "psecio/iniscan=dev-master"

    $ iniscan scan --path=/etc/php5/cli/php.ini
    $ iniscan scan --path=/etc/php5/fpm/php.ini
    $ iniscan scan --path=/etc/php5/apache2/php.ini


## Code Sniffer

> http://pear.php.net/package/PHP_CodeSniffer/

    $ sudo pear install PHP_CodeSniffer

    $ phpcs test.php
    $ phpcs --standard=psr test.php
    $ phpcs --standard=psr1 test.php
    $ phpcs --standard=psr2 test.php


## PHPCS Fixer

> https://github.com/fabpot/PHP-CS-Fixer

    $ sudo curl http://cs.sensiolabs.org/get/php-cs-fixer.phar -o /usr/local/bin/phpcs-fixer 
    $ sudo chmod 775 /usr/local/bin/phpcs-fixer

    $ phpcs-fixer fix test.php

## PHPLOC

> https://github.com/sebastianbergmann/phploc

    $ composer global require 'phploc/phploc=*'

## PHPunit

> http://phpunit.de

    $ wget https://phar.phpunit.de/phpunit.phar
    $ chmod +x phpunit.phar
    $ sudo mv phpunit.phar /usr/local/bin/phpunit

    $ phpunit


## Node.JS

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


## Gems

    $ sudo gem install sass
    $ sudo gem install scss-lint
    $ sudo gem install compass

 

   

   