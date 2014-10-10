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
 


   

   










  
  






