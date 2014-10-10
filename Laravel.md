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




  
  






