## Vagrant Release 
Currently using: 1.7.2

https://releases.hashicorp.com/vagrant/1.8.1/vagrant_1.8.1.msi

## Root Access

username: `root`  
password: `vagrant`  

## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* ubuntu/trusty32
* ubuntu/trusty64

## Add

    $ vagrant box add ubuntu/trusty32

## Up 

    $ vagrant init ubuntu/trusty32
    $ vagrant up
    $ vagrant ssh

## Setup
   
    $ sudo -s
    $ apt-get update
    
## Vagrant File

Open via sublime and change syntax to Ruby and change line below.

    config.vm.network "private_network", ip: "10.10.10.10"    
    config.vm.synced_folder "./www", "/usr/share/nginx/html", id: "vagrant-root", 
        owner: "vagrant",
        group: "www-data",
        mount_options: ["dmode=775,fmode=664"]
        
    config.vm.provider "virtualbox" do |vb|
        vb.customize ["modifyvm", :id, "--memory", "1024"]
    end

Then create a folder ./www 

    $ vagrant reload


## Vagrant SSH

On windows using `putty`

- Convert the `%USERPROFILE%\.vagrant.d\insecure_private_key` to .ppk using `PuTTYGen`
  Example location: `C:\Users\User\.vagrant.d\insecure_private_key`
- `Connection` > `SSH` > `Auth` > `Private key file`
- Host: `10.10.10.10`
- Port: `22`
- Default user: `vagrant`
 

## Vagrant cant mount issues (Not sure why?)

[Ticket issue](https://github.com/mitchellh/vagrant/issues/3341)

    $ vagrant plugin install vagrant-vbguest  
    $ vagrant up  
    $ vagrant ssh  
    $ sudo ln -s /opt/VBoxGuestAdditions-4.3.10/lib/VBoxGuestAdditions /usr/lib/VBoxGuestAdditions  
    $ vagrant reload  


## Standard Installation Checklist

* [Workflow](https://github.com/groovey/Workflow)
* [DNS](https://github.com/pokoot/Notes/wiki/DNS)
* [Linux](https://github.com/pokoot/Notes/wiki/Linux)
* [Nginx](https://github.com/pokoot/Notes/wiki/Nginx)
* [Php5-Fpm](https://github.com/pokoot/Notes/wiki/Php5-Fpm) 
* [Percona](https://github.com/pokoot/Notes/wiki/Percona) 