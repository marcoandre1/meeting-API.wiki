## Setup process
```
// Fetch composer from getcomposer.org
// Create Laravel project with composer
composer create-project laravel/laravel PROJECT_FOLDER
// Configure .env file (database)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```
- To enable **cors** you will need to add a third party package. Take a look at the question in [Stackoverflow](https://stackoverflow.com/questions/55346154/how-to-enable-cors-in-laravel).

## Designing and structuring a RESTful service
1. Decomposing your service
2. Data formats and when to use them
3. HTTP methods and API endpoints
4. Route protection and URL styles

### Meeting Scheduler API (project description)
Users should be able to create, update, and delete meetings.  
Furthermore, other users should be able to register and unregister for any created meetings.  
Lastly, it should be possible to retrieve a list of all meetings or data about an individual meeting.  

### Meeting Scheduler: Requests & Responses
#### Authentication required
- **Create Meeting** _(POST)_:
  - Receive: Title, Description, Time, User ID
  - Send: Message, Summary, Meeting URL, Participants
> /api/v1/meeting
- **Update Meeting** _(PATCH)_:
  - Receive: Title, Description, Time Meeting ID, User ID
  - Send: Message, Summary, Meeting URL, Participants
> /api/v1/meeting
- **Delete Meeting** _(DELETE)_:
  - Receive: Meeting ID, User ID
  - Send: Message
> /api/v1/meeting
- **Register for Meeting** _(POST)_:
  - Receive: User ID, Meeting ID
  - Send: Message, User info, Meeting info, Unregistration link
> /api/v1/meeting/registration
- **Unregister from Meeting** _(DELETE)_:
  - Receive: User ID, Meeting ID
  - Send: Message, User info, Meeting info, Registration link
> /api/v1/meeting/registration
#### No authentication required
- **Create User** _(POST)_:
  - Receive: First name, Last name, e-mail, password
  - Send: Message, Summary
> /api/v1/user
- **Get List of all Meetings** _(GET)_:
  - Receive: (no data)
  - Send: Meetings info, Lnks to individual Meetings
> /api/v1/meeting
- **Get Data about individual Meeting** _(GET)_:
  - Receive: Meeting ID
  - Send: Meeting info, Link to list of meetings
> /api/v1/meeting
- **User signin** _(POST)_:
  - Receive: e-mail, password
  - Send: ???
> /api/v1/user/signin

### Main HTTP Methods
- **GET**: Retrieve a resource
- **POST**: Add a resource
- **PUT**: Replace a ressource
- **PATCH**: Update parts of a resource
- **DELETE**: Remove a resource
> **Database Method equivalent**
- **GET** data from database 
- **INSERT** data into database
- **UPDATE** data in database by _overwriting_ of old record
- **UPDATE** data in database by _overwriting fields_ of old record
- **DELETE** data in database 

## Routing

### RESTful Routes in Laravel
- Larave uses the `ressource` method to manage RESTful routes:
```
// app/Http/routes.php
Route::ressource('post', 'PostController', [
    'only' => ['index', 'show']
});

Route::ressource('post', 'PostController', [
    'except' => ['create', 'store', 'update', 'destroy']
});
```
> In the first case we specifiy that we only want the **index** and the **show** routes.
> In the second case we specify that we want all routes, excpet the ones listed.

### RESTful Controllers in Laravel
- By default, Laravel creates the following routes:
| HTTP Method & URL      | Controller Action               |
| ----------------------:|:------------------------------- |
| GET /post              | index [show all posts]          |
| GET /post/create       | create [get creation form]      |
| POST /post             | store [store post on server]    |
| GET /post/{post}       | show [get single post]          |
| GET /post/{post}/edit  | edit [get edit form]            |
| PUT/PATCH /post/{post} | update [save update on server]  |
| DELETE /post/{post}    | destroy [delete post on server] |

### Creating a RESTful Controller
```
php artisan make:controller PostController --resource

// app/Http/Controllers/PostController.php
// ...
public function store (Request $request) {
    // Controller Logic
}
```
> The `resource` flag populates the PostController with the default methods, eg. **store**.

### Route Grouping
- We can apply a prefix:
```php
// app/Http/routes.php
Route::group(['prefix' => 'api/v1'], function() {
    Route::post('/post', [
        // Route Configuration
    ]);
}]);
```

### Controller Middleware
- We can also apply middleware, right in the **constructor controller**:
```php
// app/Http/Controllers/PostController.php
public function __construct()
{
    $this->middleware('auth');
    $this->middleware('log', [
        'only' => ['store', 'update']
    ]);
}
```

### Demo
- In a terminal with admin rights on windows 10:
```console
C:\Users\user_name\code > composer create-project laravel/laravel laravel-RESTful
C:\Users\user_name\code > cd laravel-RESTful
C:\Users\user_name\code\laravel-RESTful > composer require laravel/homestead --dev
C:\Users\user_name\code\laravel-RESTful > composer require laravel/ui
C:\Users\user_name\code\laravel-RESTful > vendor\\bin\\home make
```
- Open the project and modify the `.env` file to point to the right database:
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
```
- Start **vagrant** and visit your website at `homestead.test`.
- You can also **ssh** into your virtual machine to verify the database:
```console
C:\Users\user_name\code\laravel-RESTful > vagrant up
C:\Users\user_name\code\laravel-RESTful > vagrant ssh
vagrant@laravel-restful:~$ cd code
vagrant@laravel-restful:~/code$ mysql -u root
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| homestead          |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
mysql> quit;
```
> **Everything looks great!!!**
- Add the [resource controllers](https://laravel.com/docs/7.x/controllers#resource-controllers):
```console
vagrant@laravel-restful:~/code$ php artisan make:controller API/MeetingController --api
vagrant@laravel-restful:~/code$ php artisan make:controller API/RegistrationController --resource
vagrant@laravel-restful:~/code$ php artisan make:controller API/AuthController
```
- Keep only the `store` and `destroy` method in the `RegistrationController.php`.
- Because we created the `MeetingController.php` file with the api tag the `create` and `edit` methods are already not present in the file (which is what we want, so no need to modify this controller).
- Add the `store` and the `signin` methods to the `AuthController.php`.
- To add the [controller middleware](https://laravel.com/docs/7.x/controllers#controller-middleware) to the `MeetingController.php` you will need to add the **controller's constructor**:
```php
/**
 * Instantiate a new controller instance.
 *
 * @return void
 */
public function __construct()
{
    // $this->middleware('name');
}
```
- For test purpose, make sure to return a string for every method of the 3 new controllers:
```php
// eg.
public function store (Request $request)
{
    return "It works!";
}
```
- Finally, add the **routing** to the `api.php` file in the `routes` folder:
```php
Route::group(['prefix' => 'v1'], function () {
    Route::apiResource('meeting', 'API\MeetingController');

    Route::resource('meeting/registration', 'API\RegistrationController')->only([
        'store', 'destroy'
    ]);

    Route::post('user', [
        'uses' => 'API\AuthController@store'
    ]);

    Route::post('user/signin', [
        'uses' => 'API\AuthController@signin'
    ]);
});
```
> Test the routes directly on browser or postman, you should always get the string "It works!":
| HTTP Method | URL                                                 | Controller Action                  |
| -----------:|:--------------------------------------------------- |:---------------------------------- |
| GET         | http://homestead.test/api/v1/meeting                | API\MeetingController@index        |
| GET         | http://homestead.test/api/v1/meeting/1              | API\MeetingController@show         |
| POST        | http://homestead.test/api/v1/meeting                | API\MeetingController@store        |
| PATCH       | http://homestead.test/api/v1/meeting/1              | API\MeetingController@update       |
| DELETE      | http://homestead.test/api/v1/meeting/1              | API\MeetingController@destroy      |
| DELETE      | http://homestead.test/api/v1/meeting/registration/1 | API\RegistrationController@destroy |
| POST        | http://homestead.test/api/v1/meeting/registration   | API\RegistrationController@store   |
| POST        | http://homestead.test/api/v1/user                   | API\AuthController@store           |
| POST        | http://homestead.test/api/v1/user/signin            | API\AuthController@signin          |

## Request handling & responses
1. What to do with requests?
2. Responding appropriately
3. A case for input validation

### Accessing input (theory)
```php
// JSON/ urlencoded data
$title = $request->input('title');

// File
$photo = $request->file('photo');
```

### Handling input
- Modify the controllers to access correct input from the `$request`.

### Building  responses (theory)
```php
// HTML Page/view
return response()->view('index');

// JSON
return response()->json([
    'msg' => 'post created',
    'post' => [
        'title' => $post->$title
    ]
], 200);

// File download
return response()->download($pathToFile);
```
- Response content:
  - Message: Success or failure message
  - Data: Optionally attach retrieved data
  - Link: Optionally attach link to related resources

### Input validation (theory)
```php
$this->validate($request, [
    'title' => 'required|max:120',
    'content' => 'required'
]);

// Check filetype
$this->validate($request, [
    'photo' => 'mimes:jpg,png'
]);
```

## CRUD Operations
1. Quickly setup database with Migrations
2. Dive into Eloquent to model relations
3. Use Eloquent to work with data

### Create migrations
```console
vagrant@laravel-restful:~/code$ php artisan make:model Meeting -m
vagrant@laravel-restful:~/code$ php artisan make:migration create_meeting_user_table
```
- Modify the migrations files
```console
vagrant@laravel-restful:~/code$ php artisan migrate
```

### Add relations
- In `User` model:
```php
public function meetings() {
    return $this->belongsToMany('App\Meeting');
}
```
- In `Meeting` model:
```php
public function users() {
    return $this->belongsToMany('App\User');
}
```

### Add data interaction with the database
- Adjust the controllers so they can operate on the database.

## Authentication
1. Learn why session-powered authentication doesn't work
2. Explorer alternative approach
3. Understand how to implement JWT authentication

### Implementing JWT in Laravel app



