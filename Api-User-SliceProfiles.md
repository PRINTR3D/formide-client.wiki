### `GET` /db/sliceprofiles
**Description:** Get all sliceprofiles of user.

**Response:**

```js
[
  {
    "createdBy": 2,
    "version": "1.0.6",
    "name": "New Sliceprofile",
    "settings": { SLICESETTINGS },
    "createdAt": "2015-10-22T16:15:44.507Z",
    "updatedAt": "2015-10-22T16:15:44.508Z",
    "id": 1
  }
]
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).

### `GET` /db/sliceprofiles/:id
**Description:** Get a single sliceprofile.

**Response:**

```js
{
    "createdBy": 2,
    "version": "1.0.6",
    "name": "New Sliceprofile",
    "settings": { SLICESETTINGS },
    "createdAt": "2015-10-22T16:21:21.125Z",
    "updatedAt": "2015-10-22T16:21:21.125Z",
    "id": 2
}
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).

### `POST` /db/sliceprofiles
**Description:** Create a sliceprofile.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the sliceprofile |
| settings | Object | All the settings in the sliceprofile (see slicer reference) |

**Response:**

```js
{
	"message": "Sliceprofile created",
	"sliceProfile": { SLICEPROFILE }
}
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).

### `PUT` /db/sliceprofiles/:id
**Description:** Update a sliceprofile.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the sliceprofile |
| settings | Object | All the settings in the sliceprofile (see slicer reference) |

**Response:**

```js
{
	"message": "Sliceprofile updated",
	"sliceProfile": { SLICEPROFILE }
}
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).

### `DELETE` /db/sliceprofiles/:id
**Description:** Delete a sliceprofile.

**Scope:** resource.write

**Response:**

```js
{
	"message": "Sliceprofile deleted"
}
```