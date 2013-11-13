We will be using Mysql as our primary datatabase. Mysql is an open-source relational database management system (RDBMS). The SQL phrase stands for Structured Query Language.[4]


### Configuration

    $ sudo vi /etc/mysql/my.cnf

    bind-address = 192.168.1.200

### Restart Mysql

    $ sudo service mysql restart

### Connect Via CLI

    $ mysql -u root -p

> Enter `webdevel` as your password


### Phpmyadmin

    $ sudo apt-get install phpmyadmin


### Screencast

> All password set to `webdevel`


> **Step 1**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/01.png "Step 1")

> **Step 2**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/02.png "Step 2")


> **Step 3**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/03.png "Step 3")


> **Step 4**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/04.png "Step 4")


> **Step 5**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/05.png "Step 5")


> **Step 6**  

![alt text](https://raw.github.com/pokoot/tools/master/images/phpmyadmin/06.png "Step 6")


### Access Phpmyadmin Thru Browser

> http://sandbox/phpmyadmin  

> http://192.168.1.200/phpmyadmin




