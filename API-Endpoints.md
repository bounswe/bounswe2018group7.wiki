## V1

### HTTP Status Code
For a successful request, it is `200`.

For an unsuccessful request:
* If the request format is malformed (e.g. unsupported HTTP verb or missing request parameters), `400` (Bad Request)
* If the user is not logged-in or does not have the authorization to perform the request, `401` (Unauthorized).
* If the resource related to the request is not found, `404` (Not Found)
* If the resource related to the request cannot be processed (e.g. update), `422` (Unprocessable Entity)


### Response Body
For a successful request, it is a `JSON` which contains directly the attributes of the resource related to the request.

For an unsuccessful request, it is a `JSON` which contains a single key named `errors`. This key is an array of strings which are descriptive error messages.

***

### AUTHENTICATION
#### Sign-Up
```
POST /api/v1/signup/

Request Parameters:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'password': <a String of password>,
  'password_confirmation': <a String of password confirmation>,
  'full_name': <a String of full name>
}

Response Body on Success:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'full_name': <a String of full name>
}
```
#### Sign-In
```
POST /api/v1/signin/

Request Parameters:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'password': <a String of password>
}

NOTE: Either `username` or `email` should be provided. If both are present, `email` will be discarded.

Response Body on Success:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'full_name': <a String of full name>,
  'admin': <a Boolean which indicates whether the user has admin privileges or not>,
  'banned': <a Boolean which indicates whether the user has been banned from the system or not>,
  'auth_token': <a String of authentication token>
}
```

***