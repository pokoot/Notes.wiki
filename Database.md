We will be using Mysql as our primary datatabase. Mysql is an open-source relational database management system (RDBMS). The SQL phrase stands for Structured Query Language.[4]

### Phpmyadmin

    $ sudo apt-get install phpmyadmin

### Access Phpmyadmin Thru Browser

> http://sandbox/phpmyadmin/
> http://192.168.1.200/phpmyadmin/


### Configuration

    $ sudo vi /etc/mysql/my.cnf

    bind-address = 192.168.1.200

    
### Restart Mysql

    $ sudo service mysql restart

### Connect Via CLI

    $ mysql -u root -p 

> Enter webdevel as your password






