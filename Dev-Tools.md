## Common Depedencies

    $ sudo apt-get install php5-mcrypt
    $ sudo apt-get install php5-gd
    

## Composer

    $ cd /tmp
    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

    $ composer

## Linux Path

    $ export PATH=$PATH:~/.config/composer/vendor/bin/

## Iniscan

> https://github.com/psecio/iniscan

    $ composer global require psecio/iniscan

    $ ~/.config/composer/vendor/bin/iniscan scan --path=/etc/php5/fpm/php.ini 
    $ ~/.config/composer/vendor/bin/iniscan scan --path=/etc/php5/cli/php.ini
    $ ~/.config/composer/vendor/bin/iniscan scan --path=/etc/php5/apache2/php.ini

## Code Sniffer

> https://github.com/squizlabs/PHP_CodeSniffer

    $ sudo apt-get install php-pear

    $ sudo pear install PHP_CodeSniffer

    $ phpcs test.php
    $ phpcs --standard=psr test.php
    $ phpcs --standard=psr1 test.php
    $ phpcs --standard=psr2 test.php


## Phpcs Fixer

> https://github.com/fabpot/PHP-CS-Fixer

    $ sudo curl http://cs.sensiolabs.org/get/php-cs-fixer.phar -o /usr/local/bin/phpcs-fixer 
    $ sudo chmod 775 /usr/local/bin/phpcs-fixer

    $ phpcs-fixer fix test.php

## Phploc

> https://github.com/sebastianbergmann/phploc

    $ composer global require 'phploc/phploc=*'
   
    $ phphploc ./application

## Phpmetrics

> https://github.com/Halleck45/PhpMetrics

    $ wget https://github.com/Halleck45/PhpMetrics/raw/master/build/phpmetrics.phar
    $ chmod +x phpmetrics.phar
    $ mv phpmetrics.phar /usr/local/bin/phpmetrics

## Phpunit

> http://phpunit.de

    $ wget https://phar.phpunit.de/phpunit.phar
    $ sudo mv phpunit.phar /usr/local/bin/phpunit
    $ sudo chmod 775 /usr/local/bin/phpunit

    $ phpunit


## Node Js

> http://nodejs.org

    $ cd /tmp
    $ git clone git://github.com/ry/node.git
    $ cd node
    $ ./configure
    $ sudo make
    $ sudo make install
    $ sudo make doc

    $ node -v

Upgrading nodejs

    $ sudo npm cache clean -f
    $ sudo npm install -g n
    $ sudo n stable

## Npm Packages

> https://npmjs.org/

`Note: ` when using vagrant use  

`$ sudo npm install --save-dev --no-bin-links gulp-imagemin`  
`$ sudo npm install --no-bin-links`

Shared folder should be transfered to `C:/SHARED` due to windows limitation of 256 characters. 

    $ sudo npm install bower -g
    $ sudo npm install gulp -g
    $ sudo npm install jshint  -g
    $ sudo npm install csslint -g
    $ sudo npm install forever -g
    $ sudo npm install html-inspector -g
    $ sudo npm install grunt-cli -g
    $ sudo npm install less -g

## Gems

    $ sudo gem install sass
    $ sudo gem install scss-lint
    $ sudo gem install compass 

 