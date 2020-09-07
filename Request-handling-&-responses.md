## HTTP Requests
- When sending JSON requests to your application, you may access the JSON data via the `input` method as long as the `Content-Type` header of the request is properly set to `application/json`. You may even use "dot" syntax to dig into JSON arrays:
```php
$name = $request->input('user.name');
```
- For more info, see [requests](https://laravel.com/docs/7.x/requests).

## HTTP Responses
- The `json` method will automatically set the `Content-Type` header to `application/json`, as well as convert the given array to JSON using the `json_encode` PHP function:
```php
return response()->json([
    'name' => 'Abigail',
    'state' => 'CA',
]);

return response()->json([
    'msg' => 'post created',
    'post' => [
        'title' => $post->$title
    ]
], 200);
```
- For more info, see [responses](https://laravel.com/docs/7.x/responses).

## Validation
- To **validate** data, use the `validate` method provided by the `Illuminate\Http\Request` object. If the validation rules pass, your code will keep executing normally; however, if validation fails, an exception will be thrown and the proper error response will automatically be sent back to the user.
```php
/**
 * Store a new blog post.
 *
 * @param  Request  $request
 * @return Response
 */
public function store(Request $request)
{
    $validatedData = $request->validate([
        'title' => 'required|unique:posts|max:255',
        'body' => 'required',
    ]);

    // The blog post is valid...
}
```
- Alternatively, validation rules may be specified as arrays of rules instead of a single `|` delimited string:
```php
$validatedData = $request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);
```
- If your HTTP request contains "nested" parameters, you may specify them in your validation rules using "dot" syntax:
```php
$request->validate([
    'title' => 'required|unique:posts|max:255',
    'author.name' => 'required',
    'author.description' => 'required',
]);
```
- For more info, see [validation](https://laravel.com/docs/7.x/validation)
