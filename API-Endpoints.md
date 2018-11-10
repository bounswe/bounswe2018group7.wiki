[history-backend.herokuapp.com](https://history-backend.herokuapp.com/)

## V1

### HTTP Status Code
For a successful request, it is `200` (if not specified).

For an unsuccessful request:
* If the request format is malformed (e.g. missing request parameters) or the request parameters are not valid, `400` (Bad Request)
* If the user is not logged-in, `401` (Unauthorized)
* If the user does not have the authorization to perform the request, `403` (Forbidden)
* If the resource related to the request is not found, `404` (Not Found)
* If the request method is not supported, `405` (Method Not Allowed)


### Response Body
For a successful request, it is a `JSON` which contains directly the attributes of the resource related to the request.

For an unsuccessful request, it is a `JSON` which contains a single key named `errors`. This key is an Array of Strings which are descriptive error messages.


### Authentication
For requests that require a User, `Authorization` header must be provided with the value `Token <token>`. `<token>` is the `auth_token` returned in `Signin` response.


### Endpoints
* [AUTHENTICATION](#authentication-1)
* [MEMORY-POSTS](#memory-posts)

***

### AUTHENTICATION
#### Sign-Up
```
POST /api/v1/signup/

Request Parameters:
{
  "username": <a String of username>,
  "email": <a String of valid email address>,
  "password": <a String of password>,
  "password_confirmation": <a String of password confirmation>,
  "first_name": <a String of first name>,
  "last_name": <a String of last name>
}

Response Body on Success:
{
  "username": <a String of username>,
  "email": <a String of valid email address>,
  "first_name": <a String of first name>,
  "last_name": <a String of last name>,
  "admin": false,
  "confirmed": false,
  "banned": false
}

NOTE: A confirmation email will be sent to the provided `email` address.
```

#### Sign-In
```
POST /api/v1/signin/

Request Parameters:
{
  "identity": <a String of username or a valid email address> ,
  "password": <a String of password>
}

Response Body on Success:
{
  "username": <a String of username>,
  "email": <a String of valid email address>,
  "first_name": <a String of first name>,
  "last_name": <a String of last name>,
  "admin": <a Boolean which indicates whether the user has admin privileges or not>,
  "confirmed": <a Boolean which indicates whether the user has confirmed his/her email address or not>,
  "banned": <a Boolean which indicates whether the user has been banned from the system or not>,
  "auth_token": <a String of authentication token if the user is confirmed and not banned, else null>
}
```

#### Sign-Out
```
POST /api/v1/signout/

Request Headers:
"Authorization": "Token <auth_token>"

Response Body on Success:
{}
```

#### Email Confirmation Flow
Client first sends the following request to the server:
```
POST /api/v1/email_confirmation/

Request Parameters:
{
  "email": <a String of email address to which a confirmation message will be sent> 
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
  "token": <token> 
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
  "email": <a String of email address to which a password reset message will be sent> 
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
  "token": <token>
  "password": <a String of new password>,
  "password_confirmation": <a String of password confirmation>,
}

Response Body on Success:
{}
```

***

### MEMORY-POSTS
#### Get/List
```
GET /api/v1/memory_posts/<id>/

Request Parameters:
None.

Response Body on Success:
If "<id>" is provided, only the details of that Memory-Post will be returned (as in the "Create" response).
Else:
{
  "count": <An Integer which is the number of total Memory-Posts on the system>,
  "next": <A String of URL which points to the next page of results>
  "previous": <A String of URL which points to the previous page of results>
  "results": <An Array of Memory-Posts, each Memory-Post will be represented as in the response of "Create">
}

NOTES:
* Each page of results contain 10 Memory-Posts.
* Guests cannot request specific Memory-Posts.
* Guests can only get last 10 Memory-Posts.
```

#### Create
```
POST /api/v1/memory_posts/

Request Parameters:
{
  "title": <a String of Memory-Title>,
  "time": <a JSON object (plain or as a String)>,
  "location": <A JSON-Array (plain or as a String), elements of which represent Memory-Location items>,
  "story[0]": <a String or File which is a part of Memory-Story>,
  "story[1]": <a String or File which is a part of Memory-Story>,
  "story[<index>]": <a String or File which is a part of Memory-Story>,
  ...
  "tags": <A JSON-Array (plain or as a String) of Strings>
}

Response Body on Success (HTTP `201` will be returned):
{
  "id": <An Integer which is the ID of the Memory-Post in the system>,
  "username": <a String of username of the owner of the Memory-Post>,
  "title": <a String of Memory-Title>,
  "time": <a JSON object which represents a Memory-Time> or null (if there is no Memory-Time),
  "location": <a JSON-Array elements of which represent Memory-Locations>,
  "story": <a JSON-Array elements of which represent a Memory-Story item>,
  "tags": <A JSON-Array of Strings>,
  "created": <a String in the format "dd-mm-YYYY HH:MM:SS">,
  "updated": <a String in the format "dd-mm-YYYY HH:MM:SS">
}
```

#### Example for Memory-Post Creation
Request:
```
{
  "title": "My MemoryPost Title",
  "time": {"type": "duration", "data": ["1990", "2000"]},
  "location": [{"type": "path", "points": [["lat1", "lng1"], ["lat2", "lng2"]]}, {"type": "region", "name": "Istanbul"}],
  "story[0]": "My Story Text 1",
  "story[1]": <ImageFile:my_image.png>,
  "story[2]": <AudioFile:my_audio.mp3>,
  "story[3]": "My Story Text 2",
  "tags": ["tag1", "tag2", "tag3"]
}
```

Response:
```
{
  "id": 3,
  "username": "hiStory",
  "title": "My MemoryPost Title",
  "time": {"type": "duration", "data": ["1990", "2000"]},
  "location": [{"type": "path", "points": [["lat1", "lng1"], ["lat2", "lng2"]]}, {"type": "region", "name": "Istanbul"}],
  "story": [{"type": "text", "payload": "My Story Text 1"}, {"type":"image/png", "payload": "mysite.com/media/my_image.png"}, {"type":"audio/mp3", "payload": "mysite.com/media/my_audio.mp3"}, {"type": "text", "payload": "My Story Text 2"}],
  "tags": ["tag1", "tag2", "tag3"]
  "created": "28-10-2018 21:08:06",
  "updated": "28-10-2018 21:08:06"
}
```
Note that in the response, "time", "location", "story" and "tags" are not Strings. "time" is a JSON object and the other 3 are Arrays.

#### Update
```
PATCH /api/v1/memory_posts/<id>/

Request Parameters:
Same as in `Create`.

Response Body on Success:
Same as in `Create`.

NOTE: Partial update is supported. To update only the `story` part of a Memory-Post, you should send all the parts (story[0], story[1], story[2], ...) of `story` in the request parameters even if only one (or several) of them is changed by the user.
```

#### Delete
```
DELETE /api/v1/memory_posts/<id>/

Request Parameters:
None

Response Body on Success (HTTP `204` will be returned):
None

NOTE: Admins can delete any Memory-Posts.
```