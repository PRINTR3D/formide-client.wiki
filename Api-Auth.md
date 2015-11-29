These endpoints are to log users in, handle the OAuth2 flow and reset passwords.

### `POST` /auth/login ✔︎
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