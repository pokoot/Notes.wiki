## Useful Tips

> [Symbolic Link + Long Path Fixes](http://www.palladiumconsulting.com/2015/06/vagrant-npm-webpack-mocha-karma-one-big-happy-family/)

## Common Depedencies

    $ sudo apt-get install php5-mcrypt
    $ sudo apt-get install php5-gd
    

## Composer

    $ cd /tmp
    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

    $ composer

## Iniscan

> https://github.com/psecio/iniscan

    $ composer global require psecio/iniscan

    $ iniscan scan --path=/etc/php5/fpm/php.ini 
    $ iniscan scan --path=/etc/php5/cli/php.ini
    $ iniscan scan --path=/etc/php5/apache2/php.ini

## Code Sniffer

> https://github.com/squizlabs/PHP_CodeSniffer

    $ composer global require "squizlabs/php_codesniffer=*"

    $ phpcs --standard=PSR2 test.php
    $ phpcbf --standard=PSR2 test.php

## Phpcs Fixer

> https://github.com/fabpot/PHP-CS-Fixer

    $ composer global require fabpot/php-cs-fixer
    $ php-cs-fixer fix phpinfo.php
    $ php-cs-fixer fix src --level=psr2 --dry-run
    $ php-cs-fixer fix src --level=symfony

    // Most used
    $ php-cs-fixer --fixers=-unalign_double_arrow,-unalign_equals fix src

## Phploc

> https://github.com/sebastianbergmann/phploc

    $ composer global require 'phploc/phploc=*'
   
    $ phphploc ./application

## Phpmetrics

> https://github.com/Halleck45/PhpMetrics

    $ composer global require 'phpmetrics/phpmetrics'

## Phpunit

> http://phpunit.de

    $ wget https://phar.phpunit.de/phpunit.phar
    $ sudo mv phpunit.phar /usr/local/bin/phpunit
    $ sudo chmod 775 /usr/local/bin/phpunit

    $ phpunit


## Node Js

> http://nodejs.org

    $ sudo apt-get update
    $ sudo apt-get install nodejs

    $ sudo ln -s /usr/bin/nodejs /usr/bin/node

    $ node -v 

## Npm Packages

> https://npmjs.org/

    $ sudo apt-get install npm

`Note: ` when using vagrant use  

`$ sudo npm install --save-dev --no-bin-links gulp-imagemin`  
`$ sudo npm install --no-bin-links`

Shared folder should be transfered to `C:/SHARED` due to windows limitation of 256 characters. 

    $ sudo npm install bower -g
    $ sudo npm install gulp-cli -g
    $ sudo npm install jshint  -g
    $ sudo npm install csslint -g
    $ sudo npm install forever -g
    $ sudo npm install html-inspector -g
    $ sudo npm install less -g

## Gems

    $ sudo gem install sass
    $ sudo gem install scss-lint
    $ sudo gem install compass 

 