Things you need to know in-order to setup a high traffic website.

## LHNMPRR Stack

* Linux
* HAProxy
* Nginx
* Mysql
* PHP 5.5 / PHP-FPM
* Redis
* Reque


## Dependencies

Things you need to install.

    $ sudo apt-get install tcpdump 
    $ sudo apt-get install htop
    $ sudo apt-get install tree
    $ sudo apt-get install vim
    $ sudo apt-get install vnstat

## Name Service Cache Daemon

There are 2 choices here. `nscd` and `dnsmasq`. 

    $ sudo apt-get install nscd
    $ sudo service nscd start


    $ apt-get install dnsmasq
    $ vi /etc/dnsmasq.conf

    cache-size=1000
    listen-address=198.51.100.10
    local-ttl=60
    no-dhcp-interface=eth0
    no-dhcp-interface=eth1
    addn-hosts=/etc/dnsmasq.hosts

    vi /etc/dnsmasq.hosts

    198.51.100.16 server01.example
    198.51.100.17 server02.example

    $ service dnsmasq restart

Bottom line, `nscd` is easy to install.

## HAProxy (High Availability Proxy)

Website: http://www.haproxy.org/  
Tutorial: https://www.youtube.com/watch?v=dRU7rqqX7ho  


    $ apt-get install haproxy
    $ vi /etc/haproxy/haproxy.cfg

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

    backend application_servers
        mode tcp
        balance roundrobin
        option httpchk HEAD / HTTP/1.1\r\nHost:\ example.com
        option ssl-hello-chk
        server web02 192.168.1.101:80 check
        server web03 192.168.1.102:80 check

    frontend example.com
        bind *:80
        bind *:443
        mode tcp
        default_backend application_servers

    listen stats *:1936
        mode http
        stats enable
        stats uri /
        stats hide-version
        stats auth Username:Password

HAProxy won’t run until you enable the init.d script, so let’s do that now.

    $ vi /etc/default/haproxy
    
    # Set ENABLED to 1 if you want the init script to start haproxy.
    ENABLED=1

    $ service haproxy start

## Web-UI

    example.com:1936

## CLi Monitoring

Haproxy cli monitoring service

    $ sudo apt-get install hatop
    $ hatop -s /tmp/haproxy

## Automatic Failover With Keepalived

Host            

    Virtual IP (192.168.56.200)
    LoadBalancer.example.com (192.168.56.201)
    LoadBalancerSpare.example.com (192.168.56.202)

When the primary `LoadBalancer.example.com` dies. The spare part goes up automaticaly.

    $ apt-get install keepalived

    // Configure settings (LoadBalancer.example.com)  

    $ vi /etc/keepalived/keepalived.conf
    vrrp_instance VI_1 {
        interface eth0
        state MASTER
        virtual_router_id 51
        priority 101
        virtual_ipaddress {
            192.168.56.200
        }
    }

    // Configure settings (LoadBalancerSpare.example.com)  
    $ vi /etc/keepalived/keepalived.conf
    vrrp_instance VI_1 {
        interface eth0
        state MASTER
        virtual_router_id 51
        priority 100
        virtual_ipaddress {
            192.168.56.200
        }
    }

    $ sudo service keepalive start

Nice to have if you have the money to support failover.

## Tuning Linux For Network Heavy Load

TODO:: Page 22 
    









    