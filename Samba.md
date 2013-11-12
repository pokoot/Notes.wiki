Samba software, is a free, open source implementation of networking protocols to share files between UNIX/Linux and Windows computers.

`S` - Server  
`M` - Message  
`B` - Block  

### Screenshots

![alt text](https://raw.github.com/pokoot/tools/master/images/samba/01.png "Accessing via run")


![alt text](https://raw.github.com/pokoot/tools/master/images/samba/02.png "Samba")

### Add a Linux Group

> Syntax: usermod <group> <user>

    $ groupadd web
    $ usermod -a -G web web
    $ chmod -R g+w /var/www

### Create the Samba Share

    $ sudo smbpasswd -a web
    $ sudo chown web:web -Rf /var/www
    $ sudo chmod 775 -Rf /var/www

### Add a link to /var/www

    $ cd ~ && ln -s /var/www www


### Edit SMB Configuration

    $ sudo vim /etc/samba/smb.conf

workgroup = `WORKGROUP`

security = `user`


> Append the code below on smb.conf


    [www]
    path = /var/www
    available = yes
    valid users = web
    browsable = yes
    public = yes
    writable = yes
    read only = no
    umask = 0775


### Restart Samba

    $ sudo service smbd restart

### Access on Windows

    \\192.168.1.200
    \\sandbox

