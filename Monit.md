## Tutorial

[Tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-monit)

## Installation

    $ sudo apt-get install monit

## Configure

    // Backup 
    $ sudo cp /etc/monit/monitrc /etc/monit/monitrc.bak\

    $ sudo vim /etc/monit/monitrc


    set httpd port 2812
       use address 12.34.56.789  # only accept connection from localhost
       allow 0.0.0.0/0.0.0.0     # allow localhost to connect to the server and
       allow admin:monit         # require user 'admin' with password 'monit'

    // Check configuration 
    $ monit -t

    $ sudo monit reload

    $ monit start all 

    $ sudo monit status

    $ sudo monit


## Self Monitoring


`Apache:`

```bash
check process apache with pidfile /run/apache2.pid
    start program = "/etc/init.d/apache2 start" with timeout 60 seconds
    stop program  = "/etc/init.d/apache2 stop"
```

`MySQL`

```bash
check process mysqld with pidfile /var/run/mysqld/mysqld.pid
    start program = "/etc/init.d/mysql start"
    stop program = "/etc/init.d/mysql stop"
```

`Nginx`

```bash
check process nginx with pidfile /var/run/nginx.pid
    start program = "/etc/init.d/nginx start"
    stop program = "/etc/init.d/nginx stop"
```
