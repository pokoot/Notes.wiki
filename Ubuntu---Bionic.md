## Version As Of Writing

    $ lsb_release -a
    Ubuntu 18.04.1 LTS

## Static Ip Address
   
    $ sudo vim /etc/netplan/50-cloud-init.yaml

    network:
        ethernets:
            enp0s3:
                dhcp4: true
                match:
                    macaddress: 02:28:76:2f:c2:b7
                set-name: enp0s3
            enp0s8:
                addresses: [192.168.10.20/24]
                gateway4: 192.168.10.1
                dhcp4: no
                optional: true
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


## Symbolick Links

    Give shared folder access to symbolic links.

    Start -> Run: secpol.msc  
    Browse to: Security Settings -> Local Policies -> User Rights Assignments  
    Double-click Create symbolic links  
    Add yourself to the list of allowed users  

    Disable UAC  

    Start -> Control Panel -> User Accounts  
    Change User Account Control settings  
    Slide the slider down to Never notify  
  
    Finally, reboot for these changes to take effect.  

## Symbolic Links (Alternative).
   
    On cmd (administrator), c:\Program Files\Oracle\VirtualBox>

    VBoxManage.exe setextradata SANDBOX-PHP72 VBoxInternal2/SharedFoldersEnableSymlinksCreate/WWW 1

   Article Link: https://ahtik.com/fixing-your-virtualbox-shared-folder-symlink-error/