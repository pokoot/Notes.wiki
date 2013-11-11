## Intro

Webmin is a web-based system configuration tool for Unix-like systems. If you suck on system adminstration, this might be the best tool for you. A noted of advice don't install this in production environment.

## Download .deb File

> [http://www.webmin.com/](http://www.webmin.com/)

    $ wget http://prdownloads.sourceforge.net/webadmin/xxx.deb

## Install Debian Package

    $ sudo dpkg -i ./webmin_1.660_all.deb

## Force Update Missing Dependecies of Webmin

    $ sudo apt-get -f upgrade

## Access thru your Web Browser

    https://server:10000


