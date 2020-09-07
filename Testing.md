**Finally, you can test the application!**
- In postman, be sure to include the `Bearer token` when needed.
- To avoid errors, the `Headers` must always contain:

| Key              | Value            |
|:---------------- |:---------------- |
| Content-Type     | application/json |
| X-Requested-With | XMLHttpRequest   |

- Be sure to always provide the requested `Body`:
> Example for user registration at `http://homestead.test/api/v1/user`:
```json
{
    "name": "Test",
    "email": "test@test.com",
    "password": "qwerty"
}
```
> Example for sign-in at `http://homestead.test/api/v1/user/signin`:
```json
{
    "email": "test@test.com",
    "password": "qwerty"
}
```
> Example for meeting creation at `http://homestead.test/api/v1/meeting` _(Bearer token needed)_:
```json
{
    "title": "Meeting",
    "description": "Test meeting",
    "time": "202010101800EST"
}
```