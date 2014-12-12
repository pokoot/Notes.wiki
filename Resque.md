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

## Sample 

    // TODO Add symbolic link
    $ cd /path/to/php-resque/    

    $ QUEUE=notification php resque.php
    $ QUEUE=notification VERBOSE=1 php resque.php
 
    // As a daemon
    $ QUEUE=notification php resque.php &

    // Runs the queue even if the user is logged out.
    $ nohup QUEUE=notification php resque.php &
 
    // Creates multiple queue
    $ QUEUE=* COUNT=2 APP_INCLUDE="../index.php" php resque.php
 
    