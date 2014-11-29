### Mail

Exim is a message transfer agent (MTA)


### Install


    $ sudo apt-get install exim4
    $ sudo dpkg-reconfigure exim4-config









> **Step 1**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/01.png "Step 1")


> **Step 2**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/02.png "Step 3")


> **Step 3**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/03.png "Step 3")

> **Step 4**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/04.png "Step 4")


> **Step 5**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/05.png "Step 5")

> **Step 6**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/06.png "Step 6")

> **Step 7**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/07.png "Step 7")

> **Step 8**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/08.png "Step 8")

> **Step 9**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/09.png "Step 9")

> **Step 10**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/10.png "Step 10")

> **Step 11**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/11.png "Step 11")

> **Step 12**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/12.png "Step 12")

> **Step 13**  

![alt text](https://raw.github.com/pokoot/Tools/master/images/mail/13.png "Step 13")
  

### Configure Mail

    $ sudo vi /etc/exim4/passwd.client

    *:name@gmail.com:PASSWORD

    Replace "PASSWORD" with your password


### Reboot Server

    $ sudo reboot


### Restart EXIM

    $ sudo service exim4 restart


### Checking if Exim is listining to port 25

    $ sudo netstat -nap | grep exim


### Test everything out

    $ echo "This is a test." | mail -s Testing someone@gmail.com


### Check logs

    $ tail -F  /var/log/exim4/mainlog



### [[Next >>|Git]]
