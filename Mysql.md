We will be using Mysql as our primary datatabase. Mysql is an open-source relational database management system (RDBMS). The SQL phrase stands for Structured Query Language.

## Installation 
    
    $ sudo apt-get install mysql-server
    $ sudo apt-get install mysql-client
    $ sudo apt-get install php5-mysql

    // Run initial command for installation
    $ sudo mysql_install_db
    $ sudo /usr/bin/mysql_secure_installation



## Configuration

    $ sudo vi /etc/mysql/my.cnf

    bind-address = 0.0.0.0

    [mysqld]
    log_error = /tmp/mysql_error.log
    general_log_file = /tmp/mysql_query.log
    general_log = 1

    long_query_time = 1
    log_slow_queries = /tmp/mysql_slow_query.log
    log-queries-not-using-indexes

## Restart Mysql

    $ sudo service mysql restart


## Netstats 

Check if mysql is running and listining to the right ports

    $ sudo netstat -nap | grep mysql

## Outside access

    $ GRANT ALL ON *.* TO 'someuser'@'%';
    $ FLUSH PRIVILEGES;

## Update Priviledges (Secure)

    $ mysql -u root -p
    $ user mysql
    $ GRANT ALL ON *.* to root@'%' IDENTIFIED BY 'webdevel';
    $ FLUSH PRIVILEGES;
    $ SELECT host FROM mysql.user WHERE User = 'root';

## Set Root No Password

    $ use mysql;
    $ update user set password=PASSWORD("") where User='root';
    $ flush privileges;
    $ quit

## Phpmyadmin

    Download a copy from https://www.phpmyadmin.net/downloads/   

    Then paste to the shared folder:
    /usr/share/nginx/html/phpmyadmin

## Configure Phpmyadmin

    config.inc.php

    $cfg['Servers'][$i]['auth_type'] = 'config';
    $cfg['Servers'][$i]['username'] = 'root';
    $cfg['Servers'][$i]['password'] = 'webdevel';
 

## Access Phpmyadmin Thru Browser

> http://sandbox.dev/phpmyadmin
