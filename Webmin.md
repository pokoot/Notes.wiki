Webmin is a web-based system configuration tool for Unix-like systems. If you suck on system adminstration, this might be the best tool for you. A noted of advice don't install this in production environment.

### Screenshots

![alt text](https://raw.github.com/pokoot/tools/master/images/webmin.png "Webmin")


### Download .deb File

> [http://www.webmin.com/](http://www.webmin.com/)

    $ cd /tmp && wget  http://prdownloads.sourceforge.net/webadmin/webmin_1.660_all.deb

### Install Debian Package

    $ sudo dpkg -i ./webmin_1.660_all.deb

### Force Update Dependecies

    $ sudo apt-get -f upgrade

### Access Webmin

    https://sandbox:10000



### [[Next >>|Samba]]
