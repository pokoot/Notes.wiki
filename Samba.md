Samba software, is a free, open source implementation of networking protocols to share files between UNIX/Linux and Windows computers.

`S` - Server  
`M` - Message  
`B` - Block  

### Screenshots

![alt text](https://raw.github.com/pokoot/Tools/master/images/samba/01.png "Accessing via run")


![alt text](https://raw.github.com/pokoot/Tools/master/images/samba/02.png "Samba")


### Create the Samba Share

    $ sudo smbpasswd -a web
    $ sudo chown web:web -Rf /var/www/html
    $ sudo chmod 775 -Rf /var/www/html

### Add a link to /var/www/html

    $ cd ~ && ln -s /var/www/html www


### Edit SMB Configuration

    $ sudo vim /etc/samba/smb.conf

workgroup = `WORKGROUP`

security = `user`


> Append the code below to smb.conf

    [www]
    path = /var/www/html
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


### [[Next >>|Virtual Host]]
