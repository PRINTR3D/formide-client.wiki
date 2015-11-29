These endpoints are to log users in, handle the OAuth2 flow and reset passwords.

### `POST` /auth/login ✔︎
**Description:** Login user based on email address and password. Only the authorization portal of the FORMIDE platform can do this. All other applications have to use this portal (which will happen automatically when following the oauth2 flow) to get access to user data. We use Json Web Tokens (JWT) to store the session and the auth portal validates these tokens when retreiving authorization codes before redirecting back to the applications redirect url. We should strongly recommend all users to use the Facebook or Google authorization flows instead of local login to prevent any possible password storage issues.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| email | String | A valid email address |
| password | String | The password associated to this account |

**Response:**

```js
{
	"token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyIjp7ImF2YXRhciI6Imh0dHA6Ly9pbWFnZXMuZm9ybWlkZS5jb20vcGxhY2Vob2xkZXIuanBnIn0sImV4cCI6MTQ0NjA3MDczNDkyN30.zM1oE6neFv6NaQCUedglO8GnSKwRfOpe2VCWG-XgbxA",
	"expires": 1446070734927
}
```

### `POST` /auth/validate ✔︎
**Description:** Validate a JWT token. This is mainly used by the authorization portal.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| token | String | The JWT token to validate |

**Response:**

```js
{
	"message": "JWT token is valid"
}
```

### `POST` /auth/register ✔︎
**Description:** Register a new (local) user.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| username | String | Username, should be unique |
| fullName | String | The full name of the user |
| email | String | A valid email address, should be unique |
| password | String | A password between 6 and 100 characters |

**Response:**

```js
{
	"message": "User has been created",
	"user": { USER_OBJECT }
}
```

### `GET` /auth/confirm/:registrationToken ✔︎
**Description:** Confirm registration by posting the registration token (this whole url is in a clickable link in the registration email).

**Response:** When the token is correct, the user is redirected to the main platform website (myaccount.formide.com).

### `POST` /auth/forgot/:email ✔︎
**Description:** Start forgot password flow by posting email address.

**Response:**

```js
{
	"message": "Password reset email sent"
}
```

### `POST` /auth/resetpassword/:resetPasswordToken ✔︎
**Description:** Finish forgot password flow by posting reset password token (this whole url is in a clickable link in the reset password email).
