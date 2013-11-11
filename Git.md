In software development, Git /ɡɪt/ is a distributed revision control and source code management (SCM) system with an emphasis on speed.

We well be using `github.com` as our scm. Signup and register at [github.com](http://github.com)

## Install

    $ sudo apt-get install git-core

## Configure

> Apache must see your home directory

    $ chmod o+rx /var/www

> What does this means?

`o` = Others
`+ = Added
`rx` = Read and Execute
`~` = Home Directory


## Create a shortcut

    $ cd ~
    $ ln -s /var/www www


## Git Setup

    $ git config --global user.name "Kim"
    $ git config --global user.email  "name@gmail.com"


## SSH Config


    $ mkdir ~/.ssh && cd .ssh
    $ ssh-keygen -t rsa -C "name@gmail.com"

Enter file in which to save the key (/home/web/.ssh/id_rsa): `github`
Enter passphrase (empty for no passphrase):
Enter same passphrase again:

    $ cat >> ~/.ssh/config
      Host github.com
      User git
      Hostname github.com
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/github

Ctrl-C to finish


    $ chmod 700 -R ~./.ssh
    $ chmod 600 -R ~./.ssh/*



## Add SSH keys to Github.com

    $ cat ~/.ssh/github.pub

## Authorized the keys

    $ cat ~/.ssh/github.pub >> ~/.ssh/authorized_key

## Test everything out

    ssh -T git@github.com

