## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* ubuntu/trusty64

## Up 

    $ vagrant box add ubuntu/trusty64
    $ vagrant init ubuntu/trusty64
    $ vagrant up
    $ vagrant ssh

## Setup
   
    $ sudo -s
    $ apt-get update
    
## Vagrant File

Open via sublime and change syntax to Ruby and change line below.

    config.vm.network "private_network", ip: "2.2.2.2"    
    config.vm.synced_folder "./www", "/usr/share/nginx/html"
    config.vm.provider "virtualbox" do |vb|
        vb.customize ["modifyvm", :id, "--memory", "1024"]
    end

Then create a folder ./www 

    $ vagrant reload

## Nameserver

    $ sudo vim /etc/resolvconf/resolv.conf.d/head
    
    nameserver 8.8.8.8   

    $ ln -s /etc/resolvconf/resolv.conf.d/head /etc/resolv.conf
    $ resolvconf -u
    $ /etc/init.d/networking restart


## Nginx

Install a web server

    $ sudo apt-get install nginx 
    $ sudo service nginx start
    $ curl localhost

## Change Host File

    $ sudo vim /etc/host

    2.2.2.2 sandbox.com

## PHP5 - FPM

    $ sudo apt-get install php5-fpm 
    $ sudo apt-get install php5-cli
    $ sudo vim /etc/php5/fpm/php.ini
    
    cgi.fix_pathinfo=0;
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

    date.timezone = 'UTC' 

   
    
    $ sudo vim /etc/php5/fpm/pool.d/www.conf

    listen = /var/run/php5-fpm.sock

Restart php

    $ sudo service php5-fpm restart

## Configure Nginx

Remove existing configuration
   
    $ cd /etc/nginx/sites-enabled/
    $ sudo rm default
    $ sudo touch sandbox.com

    $ sudo vim /etc/nginx/sites-enabled/sandbox.com
   
    server {
            listen   80;         

            root /usr/share/nginx/html;
            index index.php index.html index.htm;

            server_name sandbox.com;

            location / {
                    try_files $uri $uri/ /index.html;
            }

            error_page 404 /404.html;

            error_page 500 502 503 504 /50x.html;
            location = /50x.html {
                  root /usr/share/nginx/html;
            }

            # pass the PHP scripts to FastCGI server listening on the php-fpm socket
            location ~ \.php$ {
                    try_files $uri =404;
                    fastcgi_pass unix:/var/run/php5-fpm.sock;
                    fastcgi_index index.php;
                    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                    include fastcgi_params;
                    
            }

            # This location block is used to view PHP-FPM stats
            # TODO: Find a way to make this work.
            location ~ ^/(php_status|php_ping)$ {
                    fastcgi_pass unix:/var/run/php5-fpm.sock;
                    fastcgi_param SCRIPT_FILENAME $fastcgi_script_name;
                    include fastcgi_params;
                    allow 127.0.0.1;
                    deny all;
            }

            # This location block is used to view nginx stats
            location /nginx_status { 
                    stub_status on;
                    access_log off;
                    allow 127.0.0.1;
                    deny all;
            }

    }

Configure nginx.conf

    $ sudo vim /etc/nginx/nginx.conf
    
    // removes caching
    sendfile off; 
       
    
Restart nginx

    $ sudo service nginx restart

    $ sudo curl 127.0.0.1/nginx_status
    $ sudo curl 127.0.0.1/php_status 

## Percona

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

## Redis

    $ sudo apt-get install build-essential
    $ sudo apt-get install tcl8.5
    $ sudo wget http://download.redis.io/releases/redis-2.8.17.tar.gz
    $ tar xzf redis-2.8.17.tar.gz
    $ cd redis-2.8.17
    $ make
    $ make test
    $ sudo make install
    $ cd utils
    $ sudo ./install_server.sh 

    // To start automatically at boot
    $ sudo update-rc.d redis_6379 defaults

Redis commands

    $ sudo service redis_6379 start
    $ sudo service redis_6379 stop

Access redis

    $ redis-cli

 






   



    
   

   

    
   