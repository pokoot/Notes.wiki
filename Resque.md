## Tutorial

[Tutorial](http://kamisama.me/2012/10/09/background-jobs-with-php-and-resque-part-1-introduction/)

## Installation

prerequisite: [Redis](https://github.com/pokoot/Notes/wiki/Redis)  
package: [php-resque](https://github.com/chrisboulton/php-resque)

```bash
{
    "require": {
        "chrisboulton/php-resque" : ">=1.2"
    }
}
```
    // On your root directory
    $ ln -s ./vendor/chrisboulton/php-resque/resque.php resque.php    

    // Temporarily add aliases or add to ~/.bash_aliases
    $ alias php-resque="php vendor/chrisboulton/php-resque/resque.php"

##  Web UI

    $ sudo apt-get install ruby 
    $ sudo gem install resque
 
    // Start
    $ sudo resque-web

    // To run on different redis server
    $ sudo resque-web -r 10.0.0.120:6379

Access server: `http://queque.com:5678`


## Parameters

- `QUEUE` : The name of the queues to poll
- `INTERVAL` : The polling interval (waiting time in seconds between each polling). Default to 5 seconds.
- `APP_INCLUDE` : Path to your application autoloader. Workers need to know where to find your jobs classes
- `COUNT` : Number of workers to create. All workers will have the same properties. Will always create one worker by default.
- `REDIS_BACKEND` : Address of your Redis server, formatted as hostname:port. e.g: 127.0.0.1:6379, or localhost:6379. Default to localhost:6379
- `VERBOSE` : 1 to enable verbose, will print basic debugging informations
- `VVERBOSE` : 1 to enable advanced verbose, will print detailed debugging informations


## Sample
       

    $ QUEUE=notification php-resque
    $ QUEUE=notification VERBOSE=1 php-resque
    $ QUEUE=notification VVERBOSE=1 php-resque
 
    // As a daemon
    $ QUEUE=notification php-resque &

    // Runs the queue even if the user is logged out.
    $ nohup QUEUE=notification php-resque &
    
    // Logs output
    $ nohup QUEUE=notification php-resque >> /tmp/log_resque.php 2>&1 &
    
    // Avoid worker permissions
    $ nohup sudo -u www-data QUEUE=notification php-resque >> /tmp/log_resque.php 2>&1 &
 
    // Creates multiple queue
    $ QUEUE=* COUNT=2 APP_INCLUDE="../index.php" php-resque
 
    // 10 Seconds polling
    $ INTERVAL=10 QUEUE=default php-resque

    // 5 Workers
    $ QUEUE=default COUNT=5 php-resque

    // Priority queues
    $ QUEUE=achievement,notification php-resque

    // Poll existing queues
    $ QUEUE=* php-resque

    // Application autoloader
    $ QUEUE=default APP_INCLUDE=/path/to/autoloader.php php-resque

## Worker Commands
    
`Note`:  
The worker id can be found by: `$ ps aux | grep resque` 
Or via the webui process number.

    // To wait for all the jobs in the middle of processing to finish
    $ kill -QUIT YOUR-WORKER-PID 

    // Kill only the child, but keep the worker 
    $ kill -USR1 YOUR-WORKER-PID

    // Pause worker
    $ kill -USR2 YOUR-WORKER-PID

    // Resume a paused worker
    $ kill -CONT YOUR-WORKER-PID

## Example.

    $ QUEUE=test:email INTERVAL=10 COUNT=2 APP_INCLUDE='worker.php' php vendor/chrisboulton/php-resque/resque.php

`job.php`

```php
<?php

include './vendor/autoload.php';


Resque::setBackend('localhost:6379');

Resque::enqueue('test:email', 'Mail', array(
    'to' => 'pokoot@mail.com',
    'subject' => 'hi!',
    'body' => 'this is a test content',
    'time' => time()
));
```

`worker.php`

```php
<?php
include './vendor/autoload.php';
class Mail
{
    public function perform()
    {
        $to      = $this->args['to'];
        $subject = $this->args['subject'];
        $body    = $this->args['body'];
        $time    = $this->args['time'];

        file_put_contents("$time.log", $to . time() );

		mail($to, $subject, $body);
		sleep(20);
    }
}
```







    