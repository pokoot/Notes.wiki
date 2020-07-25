## Installing php 7.0 on ubuntu/trusty64 (14.04)

Tutorial: https://www.digitalocean.com/community/tutorials/how-to-upgrade-to-php-7-on-ubuntu-14-04

    $ sudo add-apt-repository ppa:ondrej/php
    $ sudo apt-get install -y language-pack-en-base
    $ sudo LC_ALL=en_US.UTF-8 add-apt-repository ppa:ondrej/php

    $ sudo apt-get update
    $ sudo apt-get install php7.0
    $ sudo apt-get install php7.0-mysql
    
## Install Depedencies

    $ sudo apt-get install php7.0-zip 
    $ sudo apt-get install php7.0-curl 
    $ sudo apt-get install php7-0.mcrypt 
    $ sudo apt-get install php7.0-xml 
    $ sudo apt-get install php7.0-dev
    $ sudo apt-get install php-pear
    $ sudo apt-get install php7.0-dev
    $ sudo apt-get install php7.0-zip
    $ sudo apt-get install php7.0-curl
    $ sudo apt-get install php7.0-gd
    $ sudo apt-get install php7.0-mysql
    $ sudo apt-get install php7.0-mcrypt
    $ sudo apt-get install php7.0-xml
    $ sudo apt-get install libapache2-mod-php7.0
 


## Php.ini

    $ php --ini

    $ sudo vim /etc/php/7.0/apache2/php.ini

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



