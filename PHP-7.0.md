Installing php 7.0 on ubuntu/trusty64 (14.04)

Tutorial: https://www.digitalocean.com/community/tutorials/how-to-upgrade-to-php-7-on-ubuntu-14-04

    $ sudo add-apt-repository ppa:ondrej/php
    $ sudo apt-get install -y language-pack-en-base
    $ sudo LC_ALL=en_US.UTF-8 add-apt-repository ppa:ondrej/php

    $ sudo apt-get update
    $ sudo apt-get install php7.0
    $ sudo apt-get install php7.0-mysql
    
Install Optional Packages 

    $ sudo apt-get install php7.0-zip php7.0-curl php7-0.mcrypt php7.0-xml php7.0-dev





