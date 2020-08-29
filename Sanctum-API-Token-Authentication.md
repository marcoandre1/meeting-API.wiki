- For more info, look at the official documentation for [Sanctum](https://laravel.com/docs/7.x/sanctum) on Laravel.
- To begin issuing tokens for users, your User model should use the `HasApiTokens` trait:
```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, Notifiable;
}
```
- To issue a token, you may use the `createToken` method. The `createToken` method returns a `Laravel\Sanctum\NewAccessToken` instance. You should display the plain-text value of the token using the `plainTextToken` property of the `NewAccessToken` instance to the user immediately after the token has been created:
```php
$token = $user->createToken('token-name');

return $token->plainTextToken;
```
- To ensure that incoming requests contain a valid API token header if the request is from a third party, you should attach the sanctum authentication guard to your API routes:
```php
Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
    return $request->user();
});
```
- **Homwever**, it is more convenient to specify middleware within your controller's constructor (see [controller middleware](https://laravel.com/docs/7.x/controllers#controller-middleware)):
```php
class UserController extends Controller
{
    /**
     * Instantiate a new controller instance.
     *
     * @return void
     */
    public function __construct()
    {
        $this->middleware('auth');

        $this->middleware('log')->only('index');

        $this->middleware('subscribed')->except('store');
    }
}
```