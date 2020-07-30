## PHP Requirements

    $ sudo apt-get install -y php7.2-bcmath

## Install bootstrap

    https://www.positronx.io/how-to-properly-install-and-use-bootstrap-in-laravel/

## Tinker

    $ php artisan tinker


    ``>>> $todo = new Todo();``
    ``[!] Aliasing 'Todo' to 'App\Todo' for this Tinker session.``
    ``=> App\Todo {#4043}``
    ``>>> $todo->text = "todo #3";``
    ``=> "todo #3"``
    ``>>> $todo->body = "Go grocery!";``
    ``=> "Go grocery!"``
    ``>>> $todo->due = "Saturday, May 2020";``
    ``=> "Saturday, May 2020"``
    ``>>> $todo->save();``
    ``=> true``
    ``>>>``
