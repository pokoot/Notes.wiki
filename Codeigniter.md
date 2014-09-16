### Codeigniter Best Practices and Notes

### .htaccess

    <IfModule mod_rewrite.c>
        Options +FollowSymLinks
        RewriteEngine on
        # Send request via index.php (again, not if its a real file or folder)
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule ^(.*)$ index.php/$1 [L]
    </IfModule>

### Configurations

./config/development  
./config/production  

    * config.php  
    * database.php

### Package Manager for Codeigniter

    http://getsparks.org/

### Composer

    on index.php

    require "/vendor/autoload.php';

    on controller
    
    <?php if( !defined('BASEPATH')) exit('No direct script access allowed');

    use Netcarver\Textile;

    ...
     
    public function index(){
        $parser = new Textile\Praser();
        $string = 'h1. Welcome' . PHP_EOL;
        $strnmg .= '* List item' . PHP_EOL;
        $string .= '* Another list item' . PHP_EOL;

        print $parser->textileThis($string);
    }

### Project Template
   
    views/layouts/layout.php

    <div class="container"
        <?php $this->load->view('navigation');

        <!-- SUBVIEW -->
        <?php $this->load->view($subview); ?>
    </div>
    

### Debugging Tips

    $message = "Hacking attempt!";
    log_message($message, 'error');
    mail('pokoot@gmail.com', 'Hack', $message);

    // Profiler
    $this->output->enable_profiler(ENVIRONMENT == 'development');

    // Benchmarking
    $this->benchmark->mark("sample_start");
    ...
    $this->benchmark->mark("sample_end");    
    



    

    


  










    



