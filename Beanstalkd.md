## Introduction 

[Basic Information](http://www.sitepoint.com/message-queues-comparing-beanstalkd-ironmq-amazon-sqs/)


## Installation 

    $ sudo apt-get install beanstalkd

    // Edit config
    $ sudo vim /etc/default/beanstalkd
    START=yes

    $ sudo service beanstalkd restart


## Package

   https://github.com/pda/pheanstalk

```json
{
  "require": {
    "pda/pheanstalk": "*"
  }
}
``` 

## GUI Console

    $ cd /usr/share/nginx/html
    $ composer create-project ptrofimov/beanstalk_console -s dev 

    $ sudo php -S 10.0.0.30:7654 -t public

Test on browser. `http://10.0.0.30:7654`    

Or just simple install nginx and put project files in. 




