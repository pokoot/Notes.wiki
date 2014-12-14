## Tutorials

[Tutorial 1](https://www.digitalocean.com/community/tutorials/how-to-install-and-setup-postfix-on-ubuntu-12-04)  
[Tutorial 2](https://www.digitalocean.com/community/tutorials/how-to-use-google-s-smtp-server)  
[Postfix and Google Apps](https://www.youtube.com/watch?v=fI0XTPdwGfQ)  

## Installation

    $ sudo apt-get install postfix

During the installation, you will see a dialogue box appear, asking you which kind of installation you would prefer. Select `Internet Site`.

    $ sudo vim /etc/postfix/main.cf
    
    myhostname = groovey.com
    mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

    $ sudo service postfix reload

`NOTE` Log file can be found at

    $ tail -f /var/log/mail.log
 


 


