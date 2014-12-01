## HAProxy (High Availability Proxy)

Website: http://www.haproxy.org/  
Tutorial: https://www.youtube.com/watch?v=dRU7rqqX7ho  

## Installation

    $ sudo apt-get install haproxy

## Enable Haproxy

HAProxy won’t run until you enable the init.d script, so let’s do that now.

    $ sudo vim /etc/default/haproxy
    
    # Set ENABLED to 1 if you want the init script to start haproxy.
    ENABLED=1

## Start

    $ service haproxy start

## Haproxy.cfg
    $ sudo vim /etc/haproxy/haproxy.cfg

    global
        maxconn 50000
        user haproxy
        group haproxy
        stats socket /tmp/haproxy
        node lb1
        nbproc 1
        daemon

    defaults
        log global
        retries 3
        option dontlog-normal
        option splice-auto
        timeout connect 5000ms
        timeout client 5000ms
        timeout server 5000ms
        maxconn 50000
    
    listen stats *:1936
        mode http
        stats enable
        stats uri /
        stats hide-version
        stats auth Username:Password

    frontend example.com
        bind *:80
        bind *:443
        mode tcp
        default_backend application_servers

    backend application_servers
        mode tcp
        balance roundrobin
        option httpchk HEAD / HTTP/1.1\r\nHost:\ example.com
        #option ssl-hello-chk
        server web02 192.168.1.101:80 check
        server web03 192.168.1.102:80 check

## Web-UI

    example.com:1936

## CLi Monitoring

Haproxy cli monitoring service

    $ sudo apt-get install hatop
    $ hatop -s /tmp/haproxy