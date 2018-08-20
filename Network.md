## Broadcase Ip Address

> [Calculate your broadcast address](http://www.remotemonitoringsystems.ca/broadcast.php)

## Change Ip Address

    $ sudo vim /etc/network/interfaces

## Static IP address

    auto eth0
    iface eth0 inet static
    address 192.168.1.100
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 8.8.4.4

## Restart Network

    $ sudo service networking restart

## Check Internet

    $ ping www.google.com


 