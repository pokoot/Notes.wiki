## Tutorial

[Video 1](https://www.youtube.com/watch?v=w2A4ztnk8Fc)

## Port

Listen to all open ports
    
    $ sudo netstat -taupen  

## Scan Ports

    $ sudo apt-get install nmap
    $ sudo nmap -O xxx.xxx.xxx.xxx
    $ sudo nmap -PN xxx.xxx.xxx.xxx

More examples and tutorial [here](https://www.digitalocean.com/community/tutorials/how-to-use-nmap-to-scan-for-open-ports-on-your-vps)


## Installation

    $ sudo apt-get install ufw 

    $ sudo ufw enable
    $ sudo ufw status verbose
    $ sudo ufw default deny incoming
    $ sudo ufw default deny outgoing

    $ sudo ufw allow ssh
    $ sudo ufw allow 80

    // Ssh
    $ sudo ufw allow 443

    // Ftp
    $ sudo ufw allow ftp
    $ sudo ufw deny ftp

    // Reset 
    $ sudo ufw reset   

    $ sudo reboot

    
    



