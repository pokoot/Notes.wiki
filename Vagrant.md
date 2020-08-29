## Version 

    Vagrant 2.2.6
    Virtual Box 5.2.20

https://releases.hashicorp.com/vagrant/

## Root Access

username: `root`  
password: `vagrant`  

## Vagratbox.es
http://www.vagrantbox.es/

## Vagrant Cloud

https://vagrantcloud.com

* ubuntu/trusty32
* ubuntu/trusty64
* ubuntu/xenial32
* ubuntu/xenial64

## Add

    $ vagrant box add ubuntu/trusty64

## Up 

    $ vagrant init ubuntu/trusty64
    $ vagrant up
    $ vagrant ssh

## Setup
   
    $ sudo -s
    $ apt-get update
    
## Vagrant File

Open via sublime and change syntax to Ruby and change line below.

    config.vm.network "private_network", ip: "8.8.8.8"    
    config.vm.synced_folder "./www", "/usr/share/nginx/html", id: "vagrant-root", 
        owner: "vagrant",
        group: "www-data",
        mount_options: ["dmode=775,fmode=664"]
        
    config.vm.provider "virtualbox" do |vb|
        vb.customize ["modifyvm", :id, "--memory", "1024"]
    end

Then create a folder ./www 

    $ vagrant reload


## Symbolick Links

    Give shared folder access to symbolic links.

    Start -> Run: secpol.msc  
    Browse to: Security Settings -> Local Policies -> User Rights Assignments  
    Double-click Create symbolic links  
    Add yourself to the list of allowed users  

    Disable UAC  

    Start -> Control Panel -> User Accounts  
    Change User Account Control settings  
    Slide the slider down to Never notify  
  
    Finally, reboot for these changes to take effect.  

## Windows Long Path

> [Github Snippet](https://github.com/mitchellh/vagrant/pull/5495/commits/7d17574a76e97ec5548dce44a4d13e43886eaa6d)

    This is a fix only for vagrant 1.7.2. 
    
    D:\Program Files\HashiCorp\Vagrant\embedded\gems\gems\vagrant-1.7.2\plugins\providers\virtualbox\driver\version_4_3.rb
    
    Edit line 502

    From:
    folder[:hostpath]]

    To:
    Vagrant::Util::Platform.windows? ? ("//?/" + File.expand_path(folder[:hostpath])).gsub("/","\\") : folder[:hostpath]]    


## Vagrant SSH

On windows using `putty`

- Convert private_key file using `PuTTYGen`
  Example location:  `E:\BOX\BIONIC-72\.vagrant\machines\default\virtualbox`
- Add ppk file to putty: `Connection` > `SSH` > `Auth` > `Private key file`   
- Default user: `vagrant`
 

## Vagrant cant mount issues (only install if needed)

[Ticket issue](https://github.com/mitchellh/vagrant/issues/3341)

    $ vagrant plugin install vagrant-vbguest  
    $ vagrant up  
    $ vagrant ssh  
    $ sudo ln -s /opt/VBoxGuestAdditions-4.3.10/lib/VBoxGuestAdditions /usr/lib/VBoxGuestAdditions  
    $ vagrant reload  


## NodeJS known issues with shared folder.
    http://perrymitchell.net/article/npm-symlinks-through-vagrant-windows/

    The solution to create a shared folder and do a symlink to the shared folder.