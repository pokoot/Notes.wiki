## Hardening of Server

[Tutorial](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)

## Dependencies

Most common package I used.

    $ sudo apt-get install zip
    $ sudo apt-get install unzip
    $ sudo apt-get install tcpdump 
    $ sudo apt-get install htop
    $ sudo apt-get install tree 
    $ sudo apt-get install vnstat


## Fixing Swap File

    $ free -m
    
    Tutorial for Bionic 18.04
    https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-18-04

## Tuning For Network Heavy Load

    $ sudo sysctl -w net.core.somaxconn=100000
    $ sudo sysctl -w net.ipv4.ip_local_port_range="10000 65535"
    $ sudo sysctl -w net.ipv4.tcp_tw_reuse=1
    $ sudo sysctl -w net.ipv4.netfilter.ip_conntrack_tcp_timeout_time_wait=1
    $ sudo sysctl -w vm.swappiness=0


    // Disable time log 
    // In memory temp file 
    $ sudo vim /etc/fstab
    
    tmpfs /tmp tmpfs defaults,nosuid,noatime 0 0
    /dev/sdb1 / ext4 noatime,nodiratime,errors=remount-ro 0 1

    $ df -h


## Most Important Command In Linux

    > ps ax | grep php-fpm
    > strace -r -p 11662

## OpenSSH 

[Tutorial](https://help.ubuntu.com/12.04/serverguide/openssh-server.html)  
[Video Tutorial](https://www.youtube.com/watch?v=AyxPb-74r4U)


Remote Host (ex. 2.2.2.2)

    $ sudo useradd -m web
    $ sudo usermod web -s /bin/bash
    $ sudo passwd web

    // Authenticated user should have read and write permissions
    $ chmod 600 /home/web/.ssh/authorized_keys    

Client

    $ ssh-keygen -t rsa
    $ ssh-copy-id web@2.2.2.2


Another way of doing it.

Client

    $ scp id_rsa.pub web@2.2.2.2:/home/web/.ssh/id_rsa.pub 

Remote host

    $ cd /home/web/.ssh
    $ cat id_rsa.pub >> authorized_keys


## SCP

Some sample commands

http://www.hypexr.org/linux_scp_help.php

## Sendmail

    $ sudo apt-get install sendmail

    $ sudo vim /etc/hosts

    127.0.0.1 localhost localhost.localdomain sandbox

    $ /etc/init.d/networking stop
    $ /etc/init.d/networking start

    $ sendmailconfig

    