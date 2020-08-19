## Composer

    // Installation
    $ cd /tmp
    $ curl -sS https://getcomposer.org/installer | php
    $ sudo mv composer.phar /usr/local/bin/composer

    $ composer
   
    // To show the list of installed repository versions
    $ composer show -i

    // To show global install packages
    $ composer global show -i

    // To update all global packages.
    $ composer global update

    // To unistall global packages
    $ composer global remove phpunit/phpunit

    // Dumps the autoloader
    $ composer dump-autoload -o

## Phpcs Fixer

> https://github.com/FriendsOfPHP/PHP-CS-Fixer

    $ wget https://cs.symfony.com/download/php-cs-fixer-v2.phar -O php-cs-fixer
    $ sudo chmod a+x php-cs-fixer
    $ sudo mv php-cs-fixer /usr/local/bin/php-cs-fixer

    $ php-cs-fixer fix phpinfo.php
    $ php-cs-fixer fix src --level=psr2 --dry-run
    $ php-cs-fixer fix src --level=symfony 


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

## Phploc

> https://github.com/sebastianbergmann/phploc

    $ composer global require 'phploc/phploc=*'
   
    $ phphploc ./application

## Phpmetrics

> https://github.com/Halleck45/PhpMetrics

    $ composer global require 'phpmetrics/phpmetrics'

## Phpunit

> http://phpunit.de (Install base on php version). 
   
    // PHP 7.2
    $ wget -O phpunit https://phar.phpunit.de/phpunit-7.phar
    $ sudo mv phpunit /usr/local/bin/phpunit
    $ sudo chmod 775 /usr/local/bin/phpunit

    $ phpunit --version
    phpunit 7.5.20


## Node Js

> http://nodejs.org
   
    Updte: Install nodejs via nvm
    https://github.com/nvm-sh/nvm
  

    $ sudo apt-get update
    $ sudo apt-get install nodejs

    $ sudo ln -s /usr/bin/nodejs /usr/bin/node

    $ node -v 

## Npm Packages
> https://npmjs.org/
 
    $ sudo apt-get install npm
    $ sudo npm install -g npm@latest

    $ sudo npm install gulp-cli -g
    $ sudo npm install jshint  -g
    $ sudo npm install csslint -g
    $ sudo npm install forever -g
    $ sudo npm install html-inspector -g
    $ sudo npm install less -g
    $ sudo npm install browserify -g
    $ sudo npm install -g @vue/cli


    On Project Depedencies
    $ sudo npm install --no-bin-links

    To add a package
    $ sudo npm install --save-dev --no-bin-links gulp-imagemin

    To remove a package
    $ sudo npm rm gulp-imagemin

    To show list of global libraries
    $ sudo npm list -g

    To check the current path of the NPM modules
    $ sudo npm root -g
    /home/vagrant/npm/lib/node_modules

    Uninstall a component
    $ sudo npm uninstall bower -g

    To update all global packages
    $ sudo npm update -g

    To update a global specific package
    $ sudo npm update -g jshint


## Gems

    $ sudo gem install sass
    $ sudo gem install scss-lint

## Webpack
    
    $ sudo npm install webpack -g
    $ sudo ln -s /home/vagrant/npm/lib/node_modules/webpack/bin/webpack.js /usr/local/bin/webpack

    $ sudo npm install css-loader --save-dev
    $ sudo npm install style-loader --save-dev
    $ sudo npm install sass-loader node-sass --save-dev
