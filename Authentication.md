## Authenticate A User Once
You may use the `once` method to log a user into the application for a single request. No sessions or cookies will be utilized, which means this method may be helpful when building a stateless API:
```php
if (Auth::once($credentials)) {
    //
}
```
- For more info, see [authentication](https://laravel.com/docs/7.x/authentication)

## Hashing
You may hash a password by calling the `make` method on the `Hash` facade:
```php
<?php

namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

class UpdatePasswordController extends Controller
{
    /**
     * Update the password for the user.
     *
     * @param  Request  $request
     * @return Response
     */
    public function update(Request $request)
    {
        // Validate the new password length...

        $request->user()->fill([
            'password' => Hash::make($request->newPassword)
        ])->save();
    }
}
```
- For more info, see [hashing](https://laravel.com/docs/7.x/hashing)