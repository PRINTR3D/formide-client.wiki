### `GET` /db/printjobs
**Description:** Get all printjobs of user.

**Response:**

```js
[
  {
    "files": [
      { FILE }
    ],
    "materials": [
      { MATERIAL }
    ],
    "createdBy": 2,
    "printer": { PRINTER },
    "sliceProfile": { SLICEPROFILE },
    "sliceFinished": true,
    "sliceSettings": { SLICESETTINGS },
    "sliceMethod": "cloud",
    "responseId": "b67a7c59-f73b-437c-88cd-26619beefe7b",
    "createdAt": "2015-10-28T19:53:25.221Z",
    "updatedAt": "2015-10-28T19:53:37.673Z",
    "id": 27,
    "sliceRequest": { SLICEREQUEST },
    "sliceResponse": {
      "mode": "gcode",
      "hash": "DHivHLgkvmO60qEYD40ii987JYzaVzX23tGRhkM4c6HPPgsJVP",
      "responseId": "b67a7c59-f73b-437c-88cd-26619beefe7b",
      "version": "1.0.5",
      "amount": 2413,
      "time": 2413,
      "totalTime": 8696,
      "steps": [ SLICESTEPS ]
    }
  }
]
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).