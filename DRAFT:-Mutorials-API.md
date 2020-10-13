The Mutorials API is currently intended for usage by official apps. You will require an app code that I will give you to access the API.

All of the below documents are in JSON format.

### Create user account (sign up)
Your application will POST the user's details in the below format to the route `/api/signup`:
```json
{
    "app_code": "YOUR_APP_CODE_HERE",
    "email": "the user email",
    "username": "the username",
    "password": "the user pass",
    "age": "the user age"
}
```
A successful signup will return the following:
```json
{
    "success": true
}
```
An unsuccessful signup will return the following:
```json
{
    "success": true,
    "error": "error"
}
```
List of possible errors:
```
"That username already exists."
"That email already exists."
```

### Authenticate User
Your application will POST the user's details in the below format to the route `/api/auth`:
```json
{
    "app_code": "YOUR_APP_CODE_HERE",
    "email": "testing@example.com",
    "password": "the user pass"
}
```
A successful login will return the following:
```json
{
    "success": true,
    "user_code": "0abce0"
}
```
**Store the user code client-side, because you will need it for all future requests to the API.** Don't call this function every time the user opens the app.

An unsuccessful login will return the following:
```json
{
    "success": false,
    "error": "error"
}
```
List of possible errors:
```
"Incorrect email or password."
```

### Global Error Strings
List of errors that can be returned by any route:
```
"Error 500: Internal Server Error"
"Error 403: Forbidden. Incorrect app API code."
```
You should capture these errors and display a nicer error screen to the user (while still providing the same information).