Things you need to know in-order to setup a high traffic website.

## LHNMPRR Stack

* Linux
* HAProxy
* Nginx
* Mysql
* PHP 5.5 / PHP-FPM
* Redis
* Reque


## Tools

Things you need to install.

    $ sudo apt-get install tcpdump 
    $ sudo apt-get install htop
    $ sudo apt-get install tree
    $ sudo apt-get install vim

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









    
