## V1

### HTTP Status Code
For a successful request, it is `200`.

For an unsuccessful request:
* If the request method is not supported, `405` (Method Not Allowed)
* If the request format is malformed (e.g. missing request parameters) or the request parameters are not valid, `400` (Bad Request)
* If the user is not logged-in or does not have the authorization to perform the request, `401` (Unauthorized).
* If the resource related to the request is not found, `404` (Not Found)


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
  'first_name': <a String of first name>,
  'last_name': <a String of last name>
}

Response Body on Success:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'first_name': <a String of first name>,
  'last_name': <a String of last name>,
  'admin': false,
  'confirmed': false,
  'banned': false
}

NOTE: A confirmation email will be sent to the provided `email` address.
```

#### Sign-In
```
POST /api/v1/signin/

Request Parameters:
{
  'identity': <a String of username or a valid email address> ,
  'password': <a String of password>
}

Response Body on Success:
{
  'username': <a String of username>,
  'email': <a String of valid email address>,
  'first_name': <a String of first name>,
  'last_name': <a String of last name>,
  'admin': <a Boolean which indicates whether the user has admin privileges or not>,
  'confirmed': <a Boolean which indicates whether the user has confirmed his/her email address or not>,
  'banned': <a Boolean which indicates whether the user has been banned from the system or not>,
  'auth_token': <a String of authentication token if the user is confirmed and not banned, else null>
}
```

#### Sign-Out
```
POST /api/v1/signout/

Request Headers:
'Authorization': 'Token <auth_token>'

Response Body on Success:
{}
```

#### Email Confirmation Flow
Client first sends the following request to the server:
```
POST /api/v1/email_confirmation/

Request Parameters:
{
  'email': <a String of email address to which a confirmation message will be sent> 
}

Response Body on Success:
{}
```
Server sends a message which contains a link in the format `<frontend_base_confirmation_url>?token=<token>` (`<frontend_base_confirmation_url>` is stored on the server). When the user click this link in email, he/she goes to <frontend_base_confirmation_url>.
Then, client sends the following request to the server:
```
POST /api/v1/email_confirmation/

Request Parameters:
{
  'token': <token> 
}

Response Body on Success:
{}
```

#### Password Reset Flow
Client first sends the following request to the server:
```
POST /api/v1/password_reset/

Request Parameters:
{
  'email': <a String of email address to which a password reset message will be sent> 
}

Response Body on Success:
{}
```
Server sends a message which contains a link in the format `<frontend_base_password_reset_url>?token=<token>` (`<frontend_base_password_reset_url>` is stored on the server). When the user click this link in email, he/she goes to <frontend_base_password_reset_url>.
Then, client sends the following request to the server:
```
POST /api/v1/password_reset/

Request Parameters:
{
  'token': <token>
  'password': <a String of new password>,
  'password_confirmation': <a String of password confirmation>,
}

Response Body on Success:
{}
```

***