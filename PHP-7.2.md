## Bionic - Ubuntu 18.04
    
    $ sudo apt-get update
    $ sudo apt-get upgrade

## Bionic - PHP 7.2

    $ sudo apt-get install php
    $ php -v
   
    $ sudo apt-get install php-pear
    $ sudo apt-get install php-fpm
    $ sudo apt-get install php-dev
    $ sudo apt-get install php-zip 
    $ sudo apt-get install php-curl
    $ sudo apt-get install php-xmlrpc
    $ sudo apt-get install php-gd
    $ sudo apt-get install php-mysql
    $ sudo apt-get install php-mbstring
    $ sudo apt-get install php-xml
    $ sudo apt-get install libapache2-mod-php
  

## Xenial - Ubuntu 16.04

    $ sudo apt-get update
    $ sudo apt-get upgrade
    
    $ sudo apt-get install python-software-properties
    $ sudo add-apt-repository ppa:ondrej/php
    $ sudo apt-get update

## Xenial - PHP 7.2

    $ sudo apt-get install php7.2
    $ php -v

    $ sudo apt-get install php-pear
    $ sudo apt-get install php7.2-curl
    $ sudo apt-get install php7.2-dev
    $ sudo apt-get install php7.2-gd
    $ sudo apt-get install php7.2-mbstring
    $ sudo apt-get install php7.2-zip
    $ sudo apt-get install php7.2-mysql
    $ sudo apt-get install php7.2-xml
 



## Php.ini

    $ php --ini

    $ sudo vim /etc/php/7.2/apache2/php.ini

    error_reporting = E_ALL | E_STRICT

    display_errors = On
    log_errors = on
    log_errors_max_len = 0
    error_log = /tmp/php_error.log

    max_execution_time = 5
    memory_limit = -1
    default_socket_timeout =  5

    file_uploads = On
    upload_tmp_dir = /tmp/php
    upload_max_filesize = 50M
    post_max_size = 50M
    max_file_uploads = 20

    date.timezone = 'UTC'

    $ sudo service apache2 restart
