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

    // To disable
    $ sudo ufw disable

    // Reset 
    $ sudo ufw reset  
 
    $ sudo ufw status verbose

## Allow 

    $ sudo ufw default deny incoming
    $ sudo ufw default allow outgoing

    // Ssh (22)
    $ sudo ufw allow ssh

    // Http (80/tcp)
    $ sudo ufw allow www 

    // Ftp (21/tcp)
    $ sudo ufw allow ftp

    // Port ranges
    $ sudo ufw allow 1000:2000/tcp
    $ sudo ufw allow 1000:2000/udp

    // Ipaddress
    $ sudo ufw allow from 192.168.1.3

## Deny & Delete

    // Deny a port
    $ sudo ufw deny ftp

    // Delete a denied rule
    $ sudo ufw delete deny ftp
   
    // Delete a port range
    $ sudo ufw delete allow 1000:2000/tcp

    // Delete ip address
    $ sudo ufw delete allow from 192.168.1.3    

 
## Restart

Reboot to take effect

    $ sudo reboot now



    
    



