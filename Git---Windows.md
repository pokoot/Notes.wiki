## Windows Clients

    TortoiseGIT : 1.8.13.0
    https://download.tortoisegit.org/tgit/

    Msysgit: 1.9.5
    https://github.com/msysgit/msysgit/releases

## Create Keys  

Open your msysgit

    $ cd /c/Users/pokoot/.ssh
    $ ssh-keygen -t rsa -b 4096 -C "pokoot@gmail.com"

Name the keys to:

    github-pokoot
    github-groovey
    bitbucket-groovey


SSH Add
 
    ssh-add github-pokoot
    ssh-add github-groovey
    ssh-add bitbucket-groovey

    ssh-add -l    



    

## Add keys to github.

    $ clip < ~/.ssh/github-groovey.pub



 