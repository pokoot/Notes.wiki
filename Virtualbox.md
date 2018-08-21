Virtual box is a free software tool from Oracle that lets you run any operating system on top of your operating system.

## My Version 

Windows 7 - Virtual Box 4.3.26

## Archieve of Virtual Box

https://www.virtualbox.org/wiki/Download_Old_Builds

## Required Softwares

1. Download a copy of virutal box software.

    > [https://www.virtualbox.org](https://www.virtualbox.org/)

2. Download Ubuntu server .iso file.

    > [https://www.ubuntu.com](https://www.virtualbox.org/)




## Step by Step Guide.

> All you need to do is follow the screen guide.

> **Step 1**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/01.png "Step 1")

> **Step 2**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/02.png "Step 2")

> **Step 3**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/03.png "Step 3")

> **Step 4**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/04.png "Step 4")

> **Step 5**  
Change to fixed if your having some problems

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/05.png "Step 5")

> **Step 6**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/06.png "Step 6")

> **Step 7**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/07.png "Step 7")

> **Step 8**  
> Point your downloaded .iso file

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/08.png "Step 8")

> **Step 9**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/09.png "Step 9")

> **Step 10**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/10.png "Step 10")

> **Step 11**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/virtualbox/11.png "Step 11")


## On Ubuntu, Install vbox additions. 

    $ sudo apt-get install virtualbox-guest-utils
    
    // Backup html folder
    $ cd /var/www
    $ sudo mv html html_original

    // Create html folder
    $ sudo mkdir html
    $ sudo mount -t vboxsf WWW /var/www/html

    // Check if mount is successful (sf_WWW)
    $ ll /media/

## Auto Mount on Startup

    $ sudo mv /var/www/html /var/www/html_original
    $ sudo mkdir /var/www/html
    $ sudo vim /etc/rc.local
    
    mount.vboxsf WWW /var/www/html vboxsf
    exit 0

## Moving or Sharing Boxes.

    Copy the .vbox and .vdi then group it to a folder name. 
    Go to Machine > Add    

## Useful Tutorial
    
    https://www.youtube.com/watch?v=ddExu55cJOI