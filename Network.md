### Broadcase Ip Address

> [Calculate your broadcast address](http://www.remotemonitoringsystems.ca/broadcast.php)

### Change Ip Address

    $ sudo vim /etc/network/interfaces

### Ipv4

> You might have a hard time on figuring on what is your ip information, so be patient. 
> YOur gateway ip address can be found in `ipconfig` of windows shell command.

    auto eth0
    iface eth0 inet static
    address 192.168.1.200
    netmask 255.255.255.0
    network 192.198.1.0
    broadcast 192.168.1.255
    gateway 192.168.1.254
    dns-nameservers 8.8.8.8 8.8.4.4


### Resolv.conf

    $ sudo vi /etc/resolv.conf

    nameserver 8.8.8.8
    nameserver 8.8.4.4


### Restart Network

    $ sudo /etc/init.d/networking restart

### Check Internet

    $ ping www.google.com


### Download Putty

> http://www.putty.org/

From now on, you will be connecting to server via ssh putty.


### Bash Aliases

    $ rm -f ~/.bash_aliases && curl -Sso ~/.bash_aliases https://raw.github.com/pokoot/tools/master/.bash_aliases


### Directory Colors

    $ rm -f ~/.dircolors && curl -Sso ~/.dircolors https://raw.github.com/pokoot/tools/master/.dircolors



### New CLI

> To take effect. Restart Terminal is required.
