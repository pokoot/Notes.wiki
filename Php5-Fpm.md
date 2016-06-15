## Installation

    $ sudo apt-get install php5-fpm php5-cli

## Php.ini (Http)

    $ sudo vim /etc/php5/fpm/php.ini
    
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

    $ sudo apt-get install php5-mcrypt
    $ sudo php5enmod mcrypt

## Php.ini (Cli)

    $ cd /etc/php5/cli
    $ sudo cp php.ini php.ini.backup

    // Do whatever you want with the ini.
  
## Conf
    
    $ sudo vim /etc/php5/fpm/pool.d/www.conf

    listen = /var/run/php5-fpm.sock

## Service

Restart server

    $ sudo service php5-fpm restart