## Version As Of Writing

    $ lsb_release -a
    Ubuntu 18.04.1 LTS

## Static Ip Address

    network: 
        ethernets: 
            enp0s3: 
                addresses[192.168.1.100/24] 
                dhcp4: no
                dhcp6: no
                gateway: 192.168.1.1
                nameservers:
                    addresses: [8.8.8.8, 8.8.4.4]
        version: 2 
    
    $ sudo netplan apply    
    $ sudo netplan --debug apply

## Adding RC Local

    $ printf '%s\n' '#!/bin/bash' 'exit 0' | sudo tee -a /etc/rc.local
    $ sudo chmod +x /etc/rc.local
    $ sudo reboot    
    
## Auto Mount Shared Folder On Startup
  
    $ sudo apt-add-repository multiverse && sudo apt-get update
    $ sudo apt-get install virtualbox-guest-utils

    $ sudo mv /var/www/html /var/www/html_original
    $ sudo mkdir /var/www/html
    $ sudo vim /etc/rc.local
    
    sleep 10
    sudo mount -t vboxsf WWW /var/www/html
    exit 0

    $ sudo reboot
