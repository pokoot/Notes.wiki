Fast, secure and stylishly simple, the Ubuntu operating system is used by 20 million people worldwide every day.

> **Step 1**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/01.png "Step 1")


> **Step 2**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/02.png "Step 3")


> **Step 3**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/03.png "Step 3")

> **Step 4**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/04.png "Step 4")


> **Step 5**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/05.png "Step 5")

> **Step 6**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/06.png "Step 6")

> **Step 7**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/07.png "Step 7")

> **Step 8**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/08.png "Step 8")

> **Step 9**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/09.png "Step 9")

> **Step 10**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/10.png "Step 10")

> **Step 11**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/11.png "Step 11")

> **Step 12**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/12.png "Step 12")

> **Step 13**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/13.png "Step 13")

> **Step 14**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/14.png "Step 14")

> **Step 15**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/15.png "Step 15")

> **Step 16**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/16.png "Step 16")

> **Step 17**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/17.png "Step 17")

> **Step 18**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/18.png "Step 18")

> **Step 19**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/19.png "Step 19")

> **Step 20**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/20.png "Step 20")

> **Step 21**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/21.png "Step 21")

> **Step 22**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/22.png "Step 22")

> **Step 23**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/23.png "Step 23")

> **Step 24**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/24.png "Step 24")

> **Step 25**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/25.png "Step 25")

> **Step 26**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/ubuntu/26.png "Step 26")


## Update copy

    $ sudo apt-get update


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
    
    sudo mount.vboxsf WWW /var/www/html vboxsf
    exit 0

## Moving or Sharing Boxes.

    Copy the .vbox and .vdi then group it to a folder name. 
    Go to Machine > Add    

## Useful Tutorial
    
    https://www.youtube.com/watch?v=ddExu55cJOI
 