## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* ubuntu/trusty64

## Up 

    $ vagrant box add ubuntu/trusty64
    $ vagrant init ubuntu/trusty64
    $ vagrant up
    $ vagrant ssh

## Setup
   
    $ sudo -s
    $ apt-get update
    
## Vagrant File

Open via sublime and change syntax to Ruby and change line below.

    config.vm.network "private_network", ip: "1.1.1.100"    
    config.vm.synced_folder "./www", "/usr/share/nginx/html"
    config.vm.provider "virtualbox" do |vb|
        vb.customize ["modifyvm", :id, "--memory", "1024"]
    end

Then create a folder ./www 

    $ vagrant reload

## Bash Aliases

    $ rm -f ~/.bash_aliases && curl -Sso ~/.bash_aliases https://raw.githubusercontent.com/pokoot/Tools/master/.bash_aliases

## Dir Colors
    $ rm -f ~/.dircolors && curl -Sso ~/.dircolors https://raw.githubusercontent.com/huyz/dircolors-solarized/master/dircolors.ansi-universal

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













