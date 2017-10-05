## account creation

create a new user by `POST`ing to `/users`
```
POST /users
{
    "email": "test@example.net",
    "first_name": "bob",
    "last_name": "smith",
    "password": "secret"
}
```
you will receive the user response, if things go smoothly
```
HTTP/1.0 200 OK
Access-Control-Allow-Origin: *
Content-Length: 207
Content-Type: application/json
Date: Thu, 05 Oct 2017 20:23:22 GMT
Server: Werkzeug/0.12.2 Python/3.6.2

{
    "_id": "59d694ba4dd6f3336d40c7af",
    "email": "test@example.net",
    "first_name": "bob",
    "instructing": [],
    "is_enabled": false,
    "last_name": "smith",
    "menteeing": [],
    "mentoring": []
}
```

users start deactivated. activate a user by `POST`ing to `/activation`
```
POST /activation
{
    "email": "test@example.net"
}
```

the api will return 200 OK and a `success` response, and an email should be sent to the user containing a link to complete activation
```
GET /activation/<jwt verification token>
```
the correct token will mark the user as enabled and redirect them to a success page.

## account authentication

once an account is activated, a user can authenticate by `POST`ing to the `/authentication` route
```
POST
{
    "email": "test@example.net",
    "password": "secret"
}
```
which should return an auth token
```
HTTP/1.0 200 OK
Access-Control-Allow-Origin: *
Content-Length: 213
Content-Type: application/json
Date: Thu, 05 Oct 2017 20:34:43 GMT
Server: Werkzeug/0.12.2 Python/3.6.2

{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciAkxmjvUzI1NiJ9.eyJleHAiOjE1MDcyMzkyODMsI145gdCI6MTUwNzIzNTY4MywibmJmIjoxNTA3MjM1NjgzLCJzdWIiOiI1OWQ2Njg1ZjRkZDZmM2M1YjQ3ZTFiMzEifQ.ZUu-Rdh8vY7ofc3cUlG0fyh6YL-$dsa"
}
```
authorized requests should contain a header
```
Authentication: Bearer <token>
```

to reset a user's password:
```
POST /authentication/reset
{
    "email": "test@example.com"
}
```

it should respond with `success` and send the user a link that will redirect to a password reset view.