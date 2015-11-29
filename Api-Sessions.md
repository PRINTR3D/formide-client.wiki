Sessions are active access tokens in use by 1st or 3rd party application.

### `GET` /auth/sessions ✔︎
**Description:** Get a list of all access tokens for a user.

**Scope:** user.write

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:**
```js

[
    {
        "userId": "2",
        "clientId": "626d80ca-c133-4273-9d07-2845d7a67c6c",
        "scopes": [
            "user.read",
            "user.full",
            "user.write",
            "resource.read",
            "resource.write"
        ],
        "token": "testToken",
        "createdAt": "2015-10-28T13:15:26.168Z",
        "updatedAt": "2015-10-28T13:15:26.168Z",
        "id": 5
    }
]
```

### `GET` /auth/sessions/:accessToken ✔︎
**Description:** Get a single access token.

**Scope:** user.write

**Response:**

```js
{
    "userId": "2",
    "clientId": "626d80ca-c133-4273-9d07-2845d7a67c6c",
    "scopes": [
        "user.read",
        "user.full",
        "user.write",
        "resource.read",
        "resource.write"
    ],
    "token": "testToken",
    "createdAt": "2015-10-28T13:15:26.168Z",
    "updatedAt": "2015-10-28T13:15:26.168Z",
    "id": 5
}
```

### `DELETE` /auth/sessions/:accessToken ✔︎
**Description:** Delete an access token (which will block access to the API by the relevant application). Keep in mind that applications might have stored data themselves (even though this is against the API fair use policy).

**Scope:** user.write

**Response:**

```js
{
    "message": "Access token removed"
}
```
