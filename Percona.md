## Tutorial

[Tutorial 1](https://www.digitalocean.com/community/tutorials/how-to-install-a-fresh-percona-server-or-replace-mysql)  
[Tutorial 2](http://www.percona.com/doc/percona-xtrabackup/2.1/howtos/setting_up_replication.html)  
[Slow Query Tutorial](https://rtcamp.com/tutorials/mysql/slow-query-log/)

## Logs

    > show global variables like 'general_log%';
    > show global variables like 'slow_query_log%';
    > show global variables like 'long%';
    > show global variables like 'log_queries%';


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
 
## Problem Installing? 

Try this it might work.

[Source](http://nilinfobin.com/2014/01/percona-server-5-55-6-installation-failed-on-ubuntu-13-0413-10amd64/)


    // The problems
    $ dpkg --get-selections | grep -i libmysqlclient18
    $ dpkg --get-selections | grep -i percona 

    // The solution
    $ sudo dpkg --purge libmysqlclient18:i386
    $ sudo dpkg --purge libmysqlclient18:amd64
    $ sudo dpkg --purge libmysqlclient18.1
    $ dpkg --get-selections | grep -i libmysql
    $ sudo dpkg --purge percona-server-client-5.6
    $ sudo dpkg --purge percona-server-server-5.6    
    $ sudo apt-get -f install


## Configure Mysql
   
Backup my.cnf

    $ sudo cp /etc/mysql/my.cnf /etc/mysql/my.cnf.backup   

Visit: https://tools.percona.com

Debugging my.cnf

    $ /usr/sbin/mysqld --help --verbose --skip-networking --defaults-file=/etc/mysql/my.cnf --pid-file=$(tempfile) 1>/dev/null
 
## Grant Access To Localhost

    $ sudo vim /etc/mysql/my.cnf
    
    bind-address = 0.0.0.0

    // Access root from anywhere
    $ mysql -u root -p 
    mysql > GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'webdevel';
    mysql > FLUSH PRIVILEGES;
    mysql > use mysql;
    mysql > select host, user from user;
   
    // Or update privileges
    mysql > update user set host='%' where user='root' and host='localhost';
 
    $ sudo service mysql restart

## Phpmyadmin

    $ sudo apt-get install phpmyadmin
    
    // or download the phpmyadmin from the website and paste to the html folder
    $ sudo ln -s /usr/share/phpmyadmin /usr/share/nginx/html

    $ sudo php5enmod mcrypt
    $ sudo service php5-fpm restart
 
## My.cnf

Don't forget to backup!

    $ sudo vim `/etc/mysql/my.cnf` 

    # 2000 connections will use ~400MB of memory.
    max_connections=2000

    # Todo Check this value.
    table_cache=250   

    query_cache_size=0
    query_cache_type=0

    # TODO on innodb!!
    # Splits up the file
    innodb_file_per_table
    innodb_file_format=barracuda
    innodb_flush_method=O_DIRECT
    innodb_flush_log_at_trx_commit=1
    innodb_log_file_size=128M 
    innodb_read_io_threads=32
    innodb_write_io_threads=32
    innodb_io_capacity = 5000
    innodb_thread_concurrency=0

    # Set this to ~90% of your memory. This is probably the most important MySQL value that you need to tune.
    innodb_buffer_pool_size=57000M      

    # Only set to 1 on your master server
    sync_binlog=1    

    # Optional of production servers
    log_error = /var/log/mysql/error.log
    slow-query-log = 1
    slow-query-log-file = /var/log/mysql/mysql-slow.log
    long_query_time = 1
    log-queries-not-using-indexes    
   
## Configure Master

    $ sudo vim /etc/mysql/my.cnf
    
    server-id = 1
    log_bin = /var/log/mysql/mysql-bin.log
    binlog_do_db = test_replication
    binlog_do_db = percona
   
    $ sudo service mysql restart

Grant slave access 
    
    mysql -u root -p
    > GRANT REPLICATION SLAVE ON *.* TO 'slave_user'@'%' IDENTIFIED BY 'webdevel';
    > FLUSH PRIVILEGES;

Backup db

    > use test_replication;
    > FLUSH TABLES WITH READ LOCK;
    > SHOW MASTER STATUS;

```bash
+------------------+----------+------------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB     | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+------------------+------------------+-------------------+
| mysql-bin.000001 |      403 | test_replication |                  |                   |
+------------------+----------+------------------+------------------+-------------------+
1 row in set (0.01 sec) 
```

Open a new window 

    // Export database  
    $ mysqldump -u root -p --opt test_replication > /tmp/test_replication.sql
    $ mysqldump -u root -p --opt percona > /tmp/percona.sql

    $ UNLOCK TABLES;
    $ QUIT

    
## Configure Slave

    $ mysql -u root -p
    > CREATE DATABASE test_replication;
    > CREATE DATABASE percona;
    > EXIT

    // Copy .sql file from master. 
    $ scp web@10.0.0.110:/tmp/test_replication.sql /tmp
    $ scp web@10.0.0.110:/tmp/percona.sql /tmp
    $ mysql -u root -p test_replication < /tmp/test_replication.sql
    $ mysql -u root -p percona < /tmp/percona.sql

    $ sudo vim /etc/mysql/my.cnf
    
    server-id = 2
    relay-log = /var/log/mysql/mysql-relay-bin.log    
    log_bin = /var/log/mysql/mysql-bin.log
    binlog_do_db = test_replication

    $ sudo service mysql restart

    $ mysql -u root -p
    > STOP SLAVE;
    > CHANGE MASTER TO 
      MASTER_HOST='10.0.0.110',
      MASTER_USER='slave_user', 
      MASTER_PASSWORD='webdevel', 
      MASTER_LOG_FILE='mysql-bin.000001', 
      MASTER_LOG_POS = 403; 

    > START SLAVE;
    > SHOW SLAVE STATUS\G

    // If there is an issue in connecting, you can try starting slave with a command to skip over it:
    > SET GLOBAL SQL_SLAVE_SKIP_COUNTER = 1; SLAVE START; 


## Slave Backup - Xtrabackup

[Tutorial 1](http://www.percona.com/doc/percona-xtrabackup/2.1/howtos/setting_up_replication.html)  
[Tutorial 2](http://dennyglee.com/2014/02/11/quick-tips-on-restoring-a-mysql-full-innobackupex-backup/)  
[Slideshare](http://www.slideshare.net/nilnandan/percona-xtrabackup-mysql-meetup-mumbai)

First, install as slave. See above for instructions. 

Edit `my.cnf` to automatically connect

    $ sudo vim /etc/mysql/my.cnf
    
    [client]
    user = root
    password = webdevel

A dedicated slave for backup.

    $ sudo apt-get install xtrabackup
    $ sudo innobackupex /backup
    $ sudo innobackupex --apply-log /backup/2014-12-07_11-57-54
    $ sudo tar -zcf backup.tar.gz /backup/2014-12-07_11-57-54

## Restoring From Backup
   
    $ mysql -u root -p
    > show variables like 'datadir';

```bash
+---------------+-----------------+
| Variable_name | Value           |
+---------------+-----------------+
| datadir       | /var/lib/mysql/ |
+---------------+-----------------+
1 row in set (0.00 sec)
```

    // Backup existing mysql data
    $ cp -Rf /var/lib/mysql /var/lib/mysql_backup
    $ sudo rm -Rf /var/lib/mysql/*

    // 1st way (best)
    $ sudo innobackupex --copy-back ./2014-12-07_13-30-30/
   
    // 2nd. Scp copy.
    // 3rd. Extract     


    $ chown -R mysql:mysql /var/lib/mysql

    $ sudo service mysql restart    

    $ mysql -u root -p
    > STOP SLAVE;
    > CHANGE MASTER TO 
      MASTER_HOST='10.0.0.110',
      MASTER_USER='slave_user', 
      MASTER_PASSWORD='webdevel', 
      MASTER_LOG_FILE='mysql-bin.000009', 
      MASTER_LOG_POS = 303; 

    > START SLAVE;
    > SHOW SLAVE STATUS\G


## Validate Data

[Tutorial 1](http://www.lexiconn.com/blog/2014/04/how-to-set-up-selective-master-slave-replication-in-mysql/)  
[Slideshare](http://www.slideshare.net/prkart/percona-tool-kitfordba)

    // Install
    $ sudo apt-get install percona-toolkit

    // Validate. Execute in master.
    $ pt-table-checksum --user=root --password=webdevel --databases test_replication,groovey --nocheck-replication-filters
    
    // Sync And Fix. Execute in Slaves
    $ pt-table-sync --execute --sync-to-master mysql-slave-01
    $ pt-table-sync --execute --sync-to-master mysql-slave-02
    $ pt-table-sync --execute --sync-to-master mysql-slave-backup

## Promote Slave To Master

(Tutorial Not Sure)  
[Tutorial 1](http://www.clusterdb.com/mysql/replication-and-auto-failover-made-easy-with-mysql-utilities)  
[Tutorial Video](https://www.youtube.com/watch?v=yZJECIq5-Ac)

On your `master`

    > DROP user `slave_user`;
    > SET GLOBAL read_only=1;
    > FLUSH TABLES WITH READ LOCK;

Promote `slave-01` to `master`

- Backup your master server databases and configurations.
- Copy my.cnf from `master` particularly `log-bin` settings
- `SHOW MASTER STATUS` to determine the bin log position.

Point slaves to `slave-01`

    > STOP SLAVE;
    > CHANGE MASTER TO MASTER_HOST="slave-01",
      MASTER_LOG_FILE="master-bin.000001", 
      MASTER_LOG_POS=98;
