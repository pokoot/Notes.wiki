In software development, Git is a distributed revision control and source code management (SCM) system with an emphasis on speed.

We wIll be using `github` as our scm. Signup and register at [github.com](http://github.com).

## Installation

    $ sudo apt-get install git-core
    $ sudo apt-get install openssh-client

## Git Config

    $ rm -f ~/.gitconfig &&  curl -Sso ~/.gitconfig https://raw.githubusercontent.com/groovey/Workflow/master/.gitconfig

## Git Setup

> Replace `name` with your name

    $ git config --global user.name "pokoot"
    $ git config --global user.email  "pokoot@gmail.com"


## SSH Config

    $ mkdir ~/.ssh 
    $ cd ~/.ssh
    $ ssh-keygen -t rsa -C "pokoot@gmail.com"

Enter file in which to save the key (/home/web/.ssh/id_rsa):  
`github-pokoot`  
`github-groovey`  
`bitbucket-pokoot`  

Enter passphrase (empty for no passphrase):  
Enter same passphrase again:  

    $ cat >> ~/.ssh/config
      Host github-pokoot
      User git
      Hostname github.com
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/github-pokoot

      Host github-groovey
      User git
      Hostname github.com
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/github-groovey

      Host bitbucket-pokoot
      User git
      Hostname bitbucket.org
      PreferredAuthentications publickey
      IdentityFile ~/.ssh/bitbucket-pokoot


> Ctrl-C to finish

    $ chmod 700 -R ~/.ssh
    $ chmod 600 -R ~/.ssh/*

## Authorized The Keys

    $ cat ~/.ssh/github-pokoot.pub >> ~/.ssh/authorized_keys
    $ cat ~/.ssh/github-groovey.pub >> ~/.ssh/authorized_keys
    $ cat ~/.ssh/bitbucket-pokoot.pub >> ~/.ssh/authorized_keys

## Add SSH Keys to Github.com and Bitbucket.org

    $ cat ~/.ssh/github-pokoot.pub
    $ cat ~/.ssh/github-groovey.pub
    $ cat ~/.ssh/bitbucket-pokoot.pub

    Github.com > Settings > SSH and GPG keys > New SSH Keys

## Test Everything Out

    $ ssh -T git@github-pokoot
    $ ssh -T git@github-groovey
    $ ssh -T git@bitbucket-pokoot

## Cloning

    git clone git@github-groovey:groovey/Test.git
    git clone git@bitbucket-pokoot:pokoot/Groovey.git Groovey

 