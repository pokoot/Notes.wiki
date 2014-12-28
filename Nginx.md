## Nginx

Install a web server

    $ sudo apt-get install nginx 
    $ sudo service nginx start
    $ curl localhost

## Secure Data Directory

    $ cd /usr/share/nginx
    $ sudo chown -Rf vagrant:www-data html
    $ sudo chmod -Rf 755 html

## Change Host File

    $ sudo vim /etc/hosts

    10.10.10.10 sandbox.com



## Nginx.conf

    $ sudo vim /etc/nginx/nginx.conf
    
    // removes caching
    sendfile off; 

    client_max_body_size 50M;

    access_log /tmp/nginx_access.log;
    error_log /tmp/nginx_error.log;
    

## Configure

Remove existing configuration
   
    $ cd /etc/nginx/sites-enabled/
    $ sudo rm default
    $ sudo touch sandbox.com

    $ sudo vim /etc/nginx/sites-enabled/sandbox.com

```nginx   
server {
        listen   80;         

        root /usr/share/nginx/html;
        index index.php index.html index.htm;

        server_name sandbox.com;

        location / {
                try_files $uri $uri/ /index.php;
                autoindex on;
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
```     
    
Restart nginx

    $ sudo service nginx restart

    $ sudo curl 127.0.0.1/nginx_status
    $ sudo curl 127.0.0.1/php_status 

## Vhost Example

    $ sudo vim /etc/nginx/sites-enabled/groovey.dev

    
```nginx    
server {
    listen   80;

    root /usr/share/nginx/html/Groovey/public;
    index index.php index.html index.php;

    server_name groovey.dev;

    location / {
            try_files $uri $uri/ /index.html;
            #autoindex on;
    }

    error_page 404 /404.html;

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
          root /usr/share/nginx/html;
    }

    location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            include fastcgi_params;

    }

}
```



