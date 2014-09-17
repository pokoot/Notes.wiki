### Codeigniter Best Practices and Notes


### Build a cms in codeigniter

    http://code.tutsplus.com/courses/build-a-cms-in-codeigniter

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
    
### Helpers

    ./config/autoload.php

    $autoload['helper] = array('url', 'html', 'form', 'general_helper');

    // Nice Helper
    https://gist.github.com/accent-interactive/3838495


### Replacing an Existing Library

    ./libraries/session.php

     <?php 
     class CI_Session {
     }

### Extending Core Class

    ./core/MY_Controller 
     
    <?php
    class MY_Controller extends CI_Controller {
        function __construct() {             
            // Check for Authentication
            $no_redirect = array("users/login");
            if($this->ion+_auth->logged_in() == false && !in_array(uri_string(), $no_redirect)) {
                redirect('users/login');
            }  
        }
    }
     
    // Your controller will now be
    <?php
    class Users extends MY_Controller {
        public function __contruct(){
            parent::__contruct();
            ...
        }

        public functin login() {
            $this->load_model('question_model');
            //$questions = $this->question_model->get_all();
            $questions = $this->question_model->get(1);
            dump($questions);
        }
    }


### MY_Model

    A good model class?

    https://github.com/jamierumbelow/codeigniter-base-model


    ./models/question_model.php

    <?php 
    class Question_model extends MY_Model {
     
        protected $belongs_to = array('user');
        protected $has_many = array('answers');

        public function __construct() {
            parent::__construct();
            $this=>_database = $this->db;
        }  
    }
      
### Caching

    // cached for 60 minutes  
    // This is only good for static pages  
    $this->output->cache(60);
    
    // APC  
    https://ellislab.com/codeigniter/user-guide/libraries/caching.html

    // Zend
    http://framework.zend.com/manual/1.12/en/zend.cache.html

   
### Modular HMVC
  
    https://wiredesignz/codeigniter=-modular-extensions-hmvc  
    https://bitbucket.org/wanwizard/modular-ci


### Migration Command Line

	<?php
	class Migrate extends CI_Controller
	{

		public function __construct ()
		{
			parent::__construct();
			
			// Only run this through terminal
			if ($this->input->is_cli_request() == FALSE) {
				show_404();
			}
			
			$this->load->library('migration');
			$this->load->dbforge();
		}

		public function latest ()
		{
			$this->migration->latest();
			echo $this->migration->error_string() . PHP_EOL;
		}

		public function reset ()
		{
			$this->migration->version(0);
			echo $this->migration->error_string() . PHP_EOL;
		}

		public function version ($version = 0)
		{
			$version = (int) $version;
			if ($version == 0) {
				die('You need to paas a version greater than zero') . PHP_EOL;
			}
			
			$this->migration->version($version);
			echo $this->migration->error_string() . PHP_EOL;
		}

	}
 


	./migrations/001_create_blog.php

	class Migration_Create_blog extends CI_Migration
	{

		public function up ()
		{
			$this->dbforge->add_field(array(
				'id' => array(
					'type' => 'INT', 
					'unsigned' => TRUE, 
					'auto_increment' => TRUE), 
				'pubdate' => array(
					'type' => 'DATETIME'), 
				'title' => array(
					'type' => 'VARCHAR', 
					'constraint' => 250), 
				'text' => array(
					'type' => 'TEXT'))
			);
			
			$this->dbforge->add_key('id', TRUE);
			$this->dbforge->create_table('blog');
		}

		public function down ()
		{
			$this->dbforge->drop_table('blog');
		}
	}


### Tips and Tricks
 
     // xss
     $this->input->post('username', TRUE);

     // Directory Structure
     $this->load->helper('directory');
     $map = directory_map('../', 1);
     dump($map);

     // Output the contents fo the view
     $data = array('name' => 'Tester 123');
     $string = $this->load->view('mailbody', array('data' => $data), TRUE);

     // Getting Configuration
     config_item('base_url');
     $this->config->item('base_url');
     dump(is_really_writable('./index.php'));




   

   



    


    

    


  










    



