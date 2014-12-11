## Installation

    $ sudo apt-get install build-essential
    $ sudo apt-get install tcl8.5
    $ cd /tmp
    $ wget http://download.redis.io/releases/redis-2.8.9.tar.gz
    $ tar xzf redis-2.8.9.tar.gz
    $ cd redis-2.8.9
    $ make
    $ make test
    $ sudo make install
    $ cd utils
    $ sudo ./install_server.sh
    
## Start
    
    $ sudo service redis_6379 start
    $ sudo service redis_6379 stop

## Cli

    $ redis-cli
    > set server:name "groovey" 
    > get server:name

## Securing Redis

    https://redislabs.com/blog/using-stunnel-to-secure-redis#.VIkdHDGUdHU


https://docs.dotcloud.com/tutorials/php/resque/

## PHPRedis (Not sure if working)

    $ sudo apt-get install build-essential
    $ pecl install igbinary
    $ git clone git://github.com/nicolasff/phpredis.git
    $ cd phpredis
    $ phpize
    $ ./configure --enable-redis-igbinary
    $ make && make install 
 
    $ sudo vim /etc/php5/fpm/php.ini
    $ sudo vim /etc/php5/conf.d/phpredis.ini  (Not sure why I cant find this).
    extension=redis.so



    

