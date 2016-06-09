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

### Update Priviledges

    $ mysql -u root -p
    $ user mysql
    $ GRANT ALL ON *.* to root@'%' IDENTIFIED BY 'webdevel';
    $ FLUSH PRIVILEGES;
    $ SELECT host FROM mysql.user WHERE User = 'root';

## Phpmyadmin

    $ sudo apt-get install phpmyadmin

    // Skip on choosing between apache & lighthttpd and press OK
    // Note vagrant does not support symlink on shared server due to security. 
    
    $ sudo ln -s /usr/share/phpmyadmin /usr/share/nginx/html

    Solution: 
    copy the folder phpmyadmin to your shared folder.

    

## Screencast


> **Step 1**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/phpmyadmin/01.png "Step 1")

> **Step 2**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/phpmyadmin/02.png "Step 2")


> **Step 3**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/phpmyadmin/03.png "Step 3")


> **Step 4**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/phpmyadmin/04.png "Step 4")


> **Step 5**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/phpmyadmin/05.png "Step 5")



## Access Phpmyadmin Thru Browser

> http://sandbox.dev/phpmyadmin
