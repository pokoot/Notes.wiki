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