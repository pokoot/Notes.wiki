## Installation

    $ sudo apt-get install php-fpm 

## Php.ini (Http)

    $ sudo vim /etc/php/7.0/fpm/php.ini
    
    cgi.fix_pathinfo=0
    error_reporting= E_ALL | E_STRICT
    display_errors = On
    log_errors = on
    log_errors_max_len = 0
    error_log = /tmp/php_nginx_error.log
  
    engine = On
    expose_php = Off
    max_execution_time = 5
    memory_limit = -1
    display_startup_errors = Off
    default_socket_timeout = 5
  
    file_uploads = On
    upload_tmp_dir = /tmp/php
    upload_max_filesize = 50M
    post_max_size = 50M
    max_file_uploads = 20

    date.timezone = 'Asia/Singapore' 

    extension = mysql.so
    extension = mysqli.so
    extension = mcrypt.so
    extension = redis.so

## Enable mcrypt

    $ sudo apt-get install php-mcrypt
    $ sudo php5enmod mcrypt

## Php.ini (Cli)

    $ cd /etc/php/7.0/cli
    $ sudo cp php.ini php.ini.backup

    // Do whatever you want with the ini.
  
## Conf
    
    $ sudo vim /etc/php/7.0/fpm/pool.d/www.conf

    listen = /run/php/php7.0-fpm.sock

## Service

Restart server

    $ sudo service php7.0-fpm restart