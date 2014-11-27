## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* hashicorp/precise64
* hashicorp/precise32


## Up 

    $ vagrant box add hashicorp/precise32
    $ vagrant init hashicorp/precise32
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
















