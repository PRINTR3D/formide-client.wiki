These endpoints are to log users in, handle the OAuth2 flow and reset passwords.

### `POST` /auth/login
**Description:** Login user based on email address and password. You'll get back an access token immediately which you can use to get access to the other protected endpoints.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| email | String | A valid email address |
| password | String | The password associated to this account |

**Response:**

```js
{
	"access_token": "YOUR_ACCESS_TOKEN"
}
```

### `GET` /auth/session
**Description:** Get active session info.

**Response:**

```js
[
  {
    "access_token": "YOUR_ACCESS_TOKEN"
  }
]
```

### `GET` /auth/tokens
**Description:** Get all active sessions. Needs admin permission.

**Response:**

```js
[]
```

### `POST` /auth/tokens
**Description:** Add an access token manually. Useful for development. Needs admin permission.

**Response:**

```js
[]
```

### `DELETE` /auth/tokens/:token
**Description:** Delete an access token, basically terminating the session.

**Response:**

```js
{
  "message": ""
}
```

### `GET` /users
**Description:** Get all users. Needs admin permission.

**Response:**

```js
[]
```

### `GET` /users/:id
**Description:** Get a single user. Needs admin permission.

**Response:**

```js
{}
```

### `POST` /users
**Description:** Add a user. Needs admin permission.

**Response:**

```js
{
  "message": ""
}
```

### `PUT` /users/:id
**Description:** Edit a user. Needs admin permission.

**Response:**

```js
{
  "message": ""
}
```

### `DELETE` /users/:id
**Description:** Delete a user. Needs admin permission.

**Response:**

```js
{
  "message": ""
}
```