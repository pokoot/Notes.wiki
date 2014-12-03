## Nameserver

    $ sudo vim /etc/resolvconf/resolv.conf.d/head
    
    nameserver 8.8.8.8   
  
    // Backup resolve.conf and delete
    $ sudo cp /etc/resolv.conf /etc/resolv.conf.backup
    $ sudo rm /etc/resolv.conf

    $ sudo ln -s /etc/resolvconf/resolv.conf.d/head /etc/resolv.conf
    $ sudo resolvconf -u
    $ sudo /etc/init.d/networking restart

## Hostname

    $ sudo vim /etc/hostname
    
    your-server-name

    $ sudo vim /etc/hosts

    127.0.0.1 your-server-name

    // Restart to take effect
    $ sudo hostname your-server-name

 


## NSCD (Name Server Cache Daemon)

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


