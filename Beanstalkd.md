## Notes to Self

Not a good choice due to in-memory design, when service crashed data is gone.

## Introduction 

[Basic Information](http://www.sitepoint.com/message-queues-comparing-beanstalkd-ironmq-amazon-sqs/)  
[Tutorial](http://www.lornajane.net/posts/2014/working-with-php-and-beanstalkd)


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


## Cli

[Tutorial](http://www.markhneedham.com/blog/2013/03/21/beanstalkd-getting-the-status-of-the-queue/)


    $ telnet localhost 11300
    > stats
    > list-tubes
    > stats-tube default

## More Examples

[Example 1](http://www.edzynda.com/working-with-queues-using-php-and-beanstalkd/)  

