## Defining Models
The easiest way to create a model instance is using the `make:model` [Artisan command](https://laravel.com/docs/7.x/artisan):

> php artisan make:model Flight

If you would like to generate a [database migration](https://laravel.com/docs/7.x/migrations) when you generate the model, you may use the `--migration` or `-m` option:

> php artisan make:model Flight --migration  
> php artisan make:model Flight -m

- For more info, see [eloquent](https://laravel.com/docs/7.x/eloquent)

## Running migrations
To run all of your outstanding migrations, execute the `migrate` Artisan command:

> `php artisan migrate`

> If you are using the [Homestead virtual machine](https://laravel.com/docs/7.x/homestead), you should run this command from within your virtual machine.
- For more info, see [migrations](https://laravel.com/docs/7.x/migrations#running-migrations)

## Table structure
To define the [Many-to-many](https://laravel.com/docs/7.x/eloquent-relationships#many-to-many) relationship, three database tables are needed: `users`, `meetings`, and `meeting_user`. The `meeting_user` table is derived from the alphabetical order of the related model names, and contains the `user_id` and `meeting_id` columns:
```
users
    id - integer
    name - string

meetings
    id - integer
    time - dateTime
    title - string
    description - text

meeting_user
    id - integer
    user_id - integer
    meeting_id - integer
```

## Demo
- Create the `Meeting` model and the migration files:
```console
vagrant@meeting-api:~/code$ php artisan make:model Meeting -m
vagrant@meeting-api:~/code$ php artisan make:migration create_meeting_user_table
```
- You do not need to modify the `users` migration file, use default.
- Modify the `meetings` migration file as follow:
```php
Schema::create('meetings', function (Blueprint $table) {
    $table->id();
    $table->timestamps();
    $table->dateTime('time');
    $table->string('title');
    $table->text('description');
});
```
- Modify the `meeting_user` migration file as follow:
```php
Schema::create('meeting_user', function (Blueprint $table) {
    $table->id();
    $table->timestamps();
    $table->integer('meeting_id');
    $table->integer('user_id');
});
```
- Create the database tables:
```console
vagrant@meeting-api:~/code$ php artisan migrate
```