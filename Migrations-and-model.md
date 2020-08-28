### Create migrations
```console
vagrant@meeting-api:~/code$ php artisan make:model Meeting -m
vagrant@meeting-api:~/code$ php artisan make:migration create_meeting_user_table
```
- Create the database tables:
```console
vagrant@laravel-restful:~/code$ php artisan migrate
```