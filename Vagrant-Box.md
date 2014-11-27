## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* hashicorp/precise64


## Up 

    $ vagrant box add hashicorp/precise64
    $ vagrant init hashicorp/precise64
    $ vagrant up
    $ vagrant ssh

## Setup
   
    $ sudo -s
    $ apt-get update
    
## Vagrant File

Open via sublime and change syntax to Ruby and change line below.

    config.vm.network "private_network", ip: "1.1.1.100"
    config.vm.synced_folder "./www", "/var/www"

Then create a folder ./www 

    $ vagrant reload


## Nginx

Install a web server

    $ sudo apt-get install nginx 
    $ sudo service nginx start
    $ curl localhost

## Change Host File

    $ sudo vim /etc/host

    1.1.1.100 sandbox.com

## Video Tutorial

https://www.youtube.com/watch?v=PmOMc4zfCSw

## Bash Aliases

    $ rm -f ~/.bash_aliases && curl -Sso ~/.bash_aliases https://raw.githubusercontent.com/pokoot/Tools/master/.bash_aliases

## Universal Colors
    $ rm -f ~/.dircolors && curl -Sso ~/.dircolors https://raw.githubusercontent.com/huyz/dircolors-solarized/master/dircolors.ansi-universal














