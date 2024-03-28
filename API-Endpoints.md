### `POST /user`
Creates a new user. If any required fields are missing or if a user with the provided email already exists, an error should be sent in lieu of a response.

#### Request
``` javascript
'UserRequestDto'
```

#### Response
``` javascript
'UserResponseDto'
```

### `GET /user/{userId}`
Returns the information of the user with the provided ID. If the user does not exist, an error should be sent in lieu of a response.

#### Response
``` javascript
'UserResponseDto'
```

### `GET /user/{userId}/rounds`
Returns all rounds created by an admin user.

#### Response
``` javascript
['RoundResponseDto']
```

### `GET /user/{userId}/teams`
Returns all teams a user belongs to.

#### Response
``` javascript
['TeamResponseDto']
```

