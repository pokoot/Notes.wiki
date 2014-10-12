### Documentation

    laravel.com/docs
    laravel.io/forum

### Generate Key

    php artisan key:generate


### Passing variable to view
    
    return View::make('home.index')->with(array('var_1' => '1', 'var_2' => '2');

    or

    $data = array('var_1' => '1');
    return View::make('home.index', $data);

    or magic method

    $view = View::make('home.index');
    $view->var_1 = '1';
    $view->var_2 = '2''
    return $view;


### Helper functions

    dd - dump and die. Eg(dd(array(...));

### Raw Query Binding

    $title = "test title";
    $body = "Some body";
    DB::query('INSERT INTO post(title, body) VALUES (:title, :body)', array( $title, $body));

### Fluent Query Builder

    DB::table('posts')->get();
    DB::table('posts')->first();
    DB::table('posts')->where('id' , '>=' , 3)->order_by('title', 'asc')->take(2)->get();
    DB::table('posts')->where('id' , '=' , 3)->only('title');  // get only 1 field
    DB::table('posts')->get(array('title as subject'));    

    // Dynamic methods
    DB::table('posts')->where_id_or_title('2', 'my title')->get();

    // Closure
    DB::table('posts')->where(function($query) {
        $query->where('id', '=', 2);
        $query->where('title', !=', 'My title');
    });
 
### Eloquent

    $user = User::find(1);
    print $user->email;

    $user = User::find(1)->only('email');


    // create a new user
    $user = new User;
    $user->email = 'jan@doe.com';
    $user->password = Has::make('123');
    $user->save();

    // Model
    class User extends Eloquent {
        private static $timestamps = false; // false ignore created_at and modified_at
    }

    or
  
    User::create(
        array( 
            'email' => 'jon@doe.com', 
            'password' => Hash::make(1234)
        )
    );

### Migration of DB

    php artisan migrate:reset
    php artisan migrate:install
    php artisan migrate:make create_users_table

    // up

    Schema::create('users', function($table) {
       $table->increments('id');
       $table->string('name', 50);
       $table->integer('age')->nullable();
       $table->string('email');
       $table->string('password');
       $table->boolean('activated')->default(0);
       $table->timestamps();
    });

    // down
    
    Schema::drop('users');

    // Then run the script
    php artisan migrate
    php artisan migrate::rollback

    // Update your tables
    php artisan migrate:make add_email_address
   
    // up
    Schema::table('users', function($table) {
       $table->string('email');
    });

    // down
    Schema::table('users'), function($table) {
       $table->drop_column('email');
    });


    // updating to unique
    // up
    $table->unique('email');
    // down
    $table->drop_unique('users_email_unique');

### Generator

    https://github.com/JeffreyWay/Laravel-4-Generators

### Sample Model

    class Url extends Eloquent {
        public static $timestamps = false;
        public statuc $rules = array( 'url' => 'required|url' );    

        public static function validate($input)
        {
            $v = Validator::make($input, static::$rules);
            return $v->fails() ? $v : true;    
        }

        public static function get_unique_short_url()
        {
            $shortened = base_convert(rand(100,999), 10, 36);
            if (static::where_shortened($shortened)->first()){
                static::get_unique_short_url();
            }
        }   
    }

### Controllers

    // Register route
    Route::get('/', 'home@index');    
    Route::get('about', 'home@about');    

    or register 
    Route::controller('modules');  // accessing http://k.com/modules/test
    Route::controller(array('home', 'users'))

    or register all
    Route::controller(Contgroller::detect());

    // Controller
    public function action_about()
    {
        return View::make('home.about');
    }    

### Restful Guides

Teach a dog to rest : http://vimeo.com/17785736

|HTTP Verb| Path |Controller#Action|Used for|  
|---|---|---|---|---|
| GET  | /photos | photos#index  | display a list of all photos  | 
| GET |  /photos/new |  photos#new |return an HTML form for creating a new photo   |  
| POST  | /photos | photos#create  | create a new photo  |  
| GET | /photos/:id | photos#show | display a specific photo |
|GET|	/photos/:id/edit	|photos#edit	|return an HTML form for editing a photo|
|PATCH/PUT	|/photos/:id	|photos#update	|update a specific photo |
|DELETE	|/photos/:id	|photos#destroy	| delete a specific photo |
    



### Restful Controller


    // Route
    Route::get('users/(:any)/edit', 'users.edit'); 

    class Users_Controller extends Base_Controller {
        public $restful = true;
        public function get_index() {
           return View::make('users.index');
        }  
        public function get_new() {      
        }
        public function post_index() {      
        }
        public function get_edit() {
        }
        public function put_update() {
        }
    }    


### Named Route
    
    Route::get('movies', array('s' => 'moviews', 'uses => 'movies@index'));
    Route::get('movies/(:any)', array('as' => 'movie', 'uses' => 'movies@show');
    Route::get('movies/new'), array('as' => 'new_movie', 'uses' => 'movies@new'));
    Route::get('movies/(:any)edit', array('as' => 'edit_movie', 'uses' => 'moviews@edit'));
    Route::get('movies', 'movies@create');
    Route::put('movies/(:any)', 'movies@update');
    Route::delete('movies/(:any)', 'movies@destroy');

    {{ HTML::link_to_route("new_movie", 'Create a new movie'); }}
    {{ HTML::link_to_route("movie", "show a moview", array(36)) }}

### Nested Controller

    // Folder path admin/...
    // Url path http://l.com/admin/preferences/edit  

    class Admin_Preferences_Controller extends Base_Controller {
       ...
    }


### Authentication

    $credentials = array(
        'username' => 'kim@pokoot.com', 
        'password' => '123456'
    );

    if ( Auth::attempt($credentials) ) {
        if (Auth::check()) return "session has been set, and user is logged in.";
    }

    // To do logout
    Auth::logout

    // Filter
    Route::get('admin', array('before' => 'auth', function () {
        $user = Auth::user();
        return 'Private area admin';
    }));


### Eloquent 201

    Class Author extends Eloquent {      
      public function posts() {
          return $this->has_many('Post');
      } 
    }

    Class Post extends Eloquent {
       public function author() {
            return $this->belongs_to('Author');
       }
    }         

    // Insert 
    Author::find(1)->posts->insert(array(
        'title' => 'My first post', 
        'body' => Body for the post'
    ));
   
    // Find
    Author::find(1)->posts;
    Author::find(1)->author;

    // Event listener
    Event::listen('laravel.query', function($sql) {
        var_dump($sql);
    });
      
    // Delete Post
    Author::find(1)->posts()->delete();

### Eager Loading
    
    $posts = Post::with('author')->where('author_id', '=', $id)->get();

    rather than
    $posts = Author:find($id)->posts()->get();

    





        
  




    



   

    












    
    
   

    

   

   










  
  

