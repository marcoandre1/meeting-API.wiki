- The first step is to install correctly Laravel on your computer. I will be using [Laravel homestead](https://laravel.com/docs/7.x/homestead). If you have any question or something is missing, you should always refer to the [Laravel documentation](https://laravel.com/docs/7.x).
- As of August 2020, you should install [virtual box](https://www.virtualbox.org/wiki/Downloads) and [vagrant](https://www.vagrantup.com/downloads.html).
- Add the `laravel/homestead` box to Vagrant
```console
C:\Users\user_name> vagrant box add laravel/homestead
```
- Download [Composer](https://getcomposer.org/)
- Vagrant works better when installed per project. Be sure to use a terminal with admin rights in windows 10:
```console
C:\Users\user_name\code> composer create-project --prefer-dist laravel/laravel meeting-API
C:\Users\user_name\code> cd meeting-API
C:\Users\user_name\code\meeting-API> composer require laravel/homestead --dev
C:\Users\user_name\code\meeting-API> composer require laravel/sanctum
C:\Users\user_name\code\meeting-API> vendor\\bin\\homestead make
C:\Users\user_name\code\meeting-API> vagrant up
C:\Users\user_name\code\meeting-API> ssh
vagrant@meeting-api:~$ cd code
vagrant@meeting-api:~/code$ php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
vagrant@meeting-api:~/code$ php artisan migrate
```

