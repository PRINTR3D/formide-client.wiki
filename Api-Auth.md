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
{
  "createdBy": {
    "email": "admin@local",
    "isAdmin": true,
    "isOwner": false,
    "createdAt": "2015-11-06T13:25:54.256Z",
    "updatedAt": "2015-11-06T13:25:54.256Z",
    "id": 1
  },
  "sessionOrigin": "local",
  "permissions": [
    "admin"
  ],
  "token": "769c25d4-bd9b-4d34-9d05-1e003fc9c068",
  "createdAt": "2015-12-01T15:56:46.026Z",
  "updatedAt": "2015-12-01T15:56:46.026Z",
  "id": 171
}
```

### `GET` /auth/tokens
**Description:** Get all active sessions. Needs admin permission.

**Response:**

```js
[
  {
    "createdBy": {
      "email": "admin@local",
      "isAdmin": true,
      "isOwner": false,
      "createdAt": "2015-11-06T13:25:54.256Z",
      "updatedAt": "2015-11-06T13:25:54.256Z",
      "id": 1
    },
    "sessionOrigin": "local",
    "permissions": [
      "admin"
    ],
    "token": "c4692348-c1e3-4876-ae51-8c2895493ad9",
    "createdAt": "2015-12-01T15:57:41.397Z",
    "updatedAt": "2015-12-01T15:57:41.397Z",
    "id": 173
  }
]
```

### `POST` /auth/tokens
**Description:** Add an access token manually. Useful for development. Needs admin permission.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| permissions | Array | Permissions needed for this access token. |

**Response:**

```js
{
  "message": "Access token created",
  "accessToken": {
    "permissions": [],
    "createdBy": 1,
    "sessionOrigin": "local",
    "token": "7b063f89-4557-4c63-a826-10acbcf58f2a",
    "createdAt": "2015-12-01T16:08:51.755Z",
    "updatedAt": "2015-12-01T16:08:51.755Z",
    "id": 174
  }
}
```

### `DELETE` /auth/tokens/:token
**Description:** Delete an access token, basically terminating the session.

**Response:**

```js
{
  "message": "Access token deleted"
}
```

### `GET` /users
**Description:** Get all users. Needs admin permission.

**Response:**

```js
[
  {
    "email": "admin@local",
    "isAdmin": true,
    "isOwner": false,
    "createdAt": "2015-11-06T13:25:54.256Z",
    "updatedAt": "2015-11-06T13:25:54.256Z",
    "id": 1
  }
]
```

### `GET` /users/:id
**Description:** Get a single user. Needs admin permission.

**Response:**

```js
{
  "email": "admin@local",
  "isAdmin": true,
  "isOwner": false,
  "createdAt": "2015-11-06T13:25:54.256Z",
  "updatedAt": "2015-11-06T13:25:54.256Z",
  "id": 1
}
```

### `POST` /users
**Description:** Add a user. Needs admin permission.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| email | String | A valid email address, unique |
| password | String | The password associated to this account |
| isAdmin | Boolean | Should  be admin, optional parameter |
| isOwner | Boolean | Should  be owner, optional parameter |

**Response:**

```js
{
  "message": "User created",
  "user": {
    "email": "user2@local",
    "isAdmin": false,
    "isOwner": false,
    "createdAt": "2015-12-01T16:14:21.919Z",
    "updatedAt": "2015-12-01T16:14:21.919Z",
    "id": 8
  }
}
```

### `PUT` /users/:id
**Description:** Edit a user. Needs admin permission.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| email | String | A valid email address, unique |
| password | String | The password associated to this account |
| isAdmin | Boolean | Should  be admin, optional parameter |
| isOwner | Boolean | Should  be owner, optional parameter |

**Response:**

```js
{
  "message": "User updated",
  "user": {
    "email": "user2@local",
    "isAdmin": false,
    "isOwner": false,
    "createdAt": "2015-12-01T16:14:21.919Z",
    "updatedAt": "2015-12-01T16:14:21.919Z",
    "id": 8
  }
}
```

### `DELETE` /users/:id
**Description:** Delete a user. Needs admin permission.

**Response:**

```js
{
  "message": "User deleted"
}
```