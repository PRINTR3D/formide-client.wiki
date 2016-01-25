### `GET` /auth/cloud/alive
**Description:** Get alive signal from device.

**Response:**

```
OK
```

### `GET` /auth/cloud/status
**Description:** Get WiFi connection status. True for connected and configured, false for otherwise.

**Response:**

``` json
{
    "connected": true
}
```

### `GET` /auth/cloud/networks
**Description:** Get a list of nearby WiFi networks to connect to.

**Response:**

``` json
{
    "network_name": {
        "ssid": "network_name"
    }
}
```

### `POST` /auth/cloud/setup
**Description:** Go to AP mode (enable access point and reset wifi connection).

### `POST` /auth/cloud/wifi
**Description:** Connect to a network.

### `POST` /auth/cloud/connect
**Description:** Connect to a network and connect the device to the Formide cloud platform (requires a Formide account).