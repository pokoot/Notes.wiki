In software development, Git is a distributed revision control and source code management (SCM) system with an emphasis on speed.

We wIll be using `github` as our scm. Signup and register at [github.com](http://github.com).

### Install

    $ sudo apt-get install git-core
    $ sudo apt-get install openssh-client

## Git Config

    $ rm -f ~/.gitconfig &&  curl -Sso ~/.gitconfig https://raw.githubusercontent.com/pokoot/Tools/master/.gitconfig

### Git Setup

> Replace `name` with your name

    $ git config --global user.name "Name"
    $ git config --global user.email  "name@gmail.com"


### SSH Config

    $ mkdir ~/.ssh && cd .ssh
    $ ssh-keygen -t rsa -C "name@gmail.com"

Enter file in which to save the key (/home/web/.ssh/id_rsa): `git`  
Enter passphrase (empty for no passphrase):  
Enter same passphrase again:  

    $ cat >> ~/.ssh/config
      Host github.com
      User git
      Hostname github.com
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/git

> Ctrl-C to finish


    $ chmod 700 -R ~/.ssh
    $ chmod 600 -R ~/.ssh/*



### Add SSH keys to Github.com

    $ cat ~/.ssh/git.pub

### Authorized the keys

    $ cat ~/.ssh/git.pub >> ~/.ssh/authorized_key



### Test Everything Out

    ssh -T git@github.com


### [[Next >>|Database]]
