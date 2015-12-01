### `GET` /auth/cloud/alive
**Description:** Get alive signal from device.

**Response:**

```
OK
```

### `POST` /auth/cloud/register
**Description:** Register device to cloud (uses websocket connection to cloud).

**Parameters:** 

| **name** | **type** | **details** |
|:---|:---|:---|
| ownerEmail | String | A valid email address |
| ownerPassword | String | A valid email address |
| registerToken | String | Token to use for registration |

**Response:**

```
```