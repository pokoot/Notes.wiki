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

    config.vm.network "private_network", ip: "1.1.1.1"

Then 

    $ vagrant reload













