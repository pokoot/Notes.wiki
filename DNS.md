## Name Service Cache Daemon

There are 2 choices here. `nscd` and `dnsmasq`. 

## NSCD

    $ sudo apt-get install nscd
    $ sudo service nscd start

## DNSMasq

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


## Nameserver

    $ sudo vim /etc/resolvconf/resolv.conf.d/head
    
    nameserver 8.8.8.8   

    $ ln -s /etc/resolvconf/resolv.conf.d/head /etc/resolv.conf
    $ resolvconf -u
    $ /etc/init.d/networking restart
