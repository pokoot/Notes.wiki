## Installation

Note: Must have at least 1Gig of RAM.

 
    // Remove mysql, make sure you backup the data.
    $ sudo apt-get remove mysql-server mysql-client mysql-common
    $ sudo apt-get autoremove


    // Add package
    $ sudo apt-key adv --keyserver keys.gnupg.net --recv-keys 1C4CBDCDCD2EFD2A
   
    // Check distribution
    $ lsb_release -c
    Codename: trusty

    // Install 
    // Note about `trusty` distribution
    $ sudo vim /etc/apt/sources.list

    deb http://repo.percona.com/apt trusty main
    deb-src http://repo.percona.com/apt trusty main

    $ sudo touch /etc/apt/preferences.d/00percona.pref
    $ sudo vim /etc/apt/preferences.d/00percona.pref

    Package: *
    Pin: release o=Percona Development Team
    Pin-Priority: 1001

    $ sudo apt-get update
    $ sudo apt-get install percona-server-server

    // Secure Mysql
    /usr/bin/mysql_secure_installation
 

## Configure Mysql
   
Backup my.cnf

    $ sudo cp /etc/mysql/my.cnf /etc/mysql/my.cnf.backup   

Visit: https://tools.percona.com

Debugging my.cnf

    $ /usr/sbin/mysqld --help --verbose --skip-networking --defaults-file=/etc/mysql/my.cnf --pid-file=$(tempfile) 1>/dev/null
 
Grant access to localhost

    $ sudo vim /etc/mysql/my.cnf
    
    bind-address = 0.0.0.0

    // Access root from anywhere
    $ mysql -u root -p 
    mysql > GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password';
    mysql > FLUSH PRIVILEGES;
    mysql > use mysql;
    mysql > select host, user from user;
   
    // Update privileges
    mysql > update user set host=’%’ where user=’root’ and host=’localhost';
 

## Phpmyadmin

    $ sudo apt-get install phpmyadmin
    
    // or download the phpmyadmin from the website and paste to the html folder
    $ sudo ln -s /usr/share/phpmyadmin /usr/share/nginx/html

    $ sudo php5enmod mcrypt
    $ sudo service php5-fpm restart
 
