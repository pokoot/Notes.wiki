## Windows Clients

    TortoiseGIT : 2.7.0.0-64bit
    https://download.tortoisegit.org/tgit

    Git for windows: 2.30.1
    https://github.com/msysgit/msysgit/releases


## Tortoisegit SSH Client

    Settings > Network > SSH Client > D:\Program Files\Git\usr\bin\ssh.exe

## Create Keys  

Open your msysgit

    $ cd /c/Users/pokoot/.ssh
    $ ssh-keygen -t rsa -C "pokoot@gmail.com"

Name the keys to:

    github-pokoot
    github-groovey
    bitbucket-pokoot


## SSH Start 
 
    eval "$(ssh-agent -s)"

    ssh-add ~/.ssh/github-pokoot
    ssh-add ~/.ssh/github-groovey
    ssh-add ~/.ssh/bitbucket-pokoot

    ssh-add -l    

## SSH Config

    cat >> ~/.ssh/config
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


Ctrl+C to finish
    

## Add keys to github.

    $ clip < ~/.ssh/github-groovey.pub
    $ clip < ~/.ssh/github-pokoot.pub
    $ clip < ~/.ssh/bitbucket-pokoot.pub


## Test

    $ ssh -T git@github-pokoot
    $ ssh -T git@github-groovey
    $ ssh -T git@bitbucket-pokoot

## Cloning

    git clone git@github-groovey:groovey/Test.git
    git clone git@bitbucket-pokoot:pokoot/Groovey.git Groovey


## FAQ and Tutorials

[Permission Denied](https://help.github.com/articles/error-permission-denied-publickey/)

[Multiple Account](https://www.youtube.com/watch?v=fnSRBRiQIU8)
