### `GET` /db/materials
**Description:** Get all materials of user.

**Response:**

```js
[
  {
    "createdBy": 2,
    "name": "PLA (1.75)",
    "type": "PLA",
    "filamentDiameter": 1750,
    "temperature": 190,
    "firstLayersTemperature": 200,
    "bedTemperature": 50,
    "firstLayersBedTemperature": 60,
    "feedrate": 100,
    "createdAt": "2015-10-22T15:17:37.652Z",
    "updatedAt": "2015-10-22T15:17:37.652Z",
    "id": 2
  }
]
```

### `GET` /db/materials/:id
**Description:** Get a single material.

**Response:**

```js
{
	"createdBy": 2,
	"name": "PLA (1.75)",
	"type": "PLA",
	"filamentDiameter": 1750,
	"temperature": 190,
	"firstLayersTemperature": 200,
	"bedTemperature": 50,
	"firstLayersBedTemperature": 60,
	"feedrate": 100,
	"createdAt": "2015-10-22T15:17:37.652Z",
	"updatedAt": "2015-10-22T15:17:37.652Z",
	"id": 2
}
```

### `POST` /db/materials
**Description:** Create a material.

**Response:**

```js
{
  "message": "Material created",
  "material": {
    "name": "PLA",
    "type": "PLA",
    "filamentDiameter": 1750,
    "temperature": 195,
    "firstLayersTemperature": 200,
    "bedTemperature": 50,
    "firstLayersBedTemperature": 60,
    "feedrate": null,
    "tags": null,
    "createdBy": 2,
    "createdAt": "2015-10-28T15:43:34.281Z",
    "updatedAt": "2015-10-28T17:06:50.540Z",
    "id": 3
  }
}
```

### `PUT` /db/materials/:id ✔︎
**Description:** Update a material.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the material |
| type | String | Type of material. For example 'PLA' |
| filamentDiameter | String | Diameter of filament in microns (1750 for most) |
| temperature | Int | Print temperature of material in celsius |
| firstLayersTemperature | Int | First layers temperature of material in celsius |
| bedTemperature | Int | Bed temperature of material in celsius |
| firstLayersBedTemperature | Int | First layers bed temperature in celsius |
| feedrate | Int | Feedrate as percentage (normally is 100) |

**Response:**

```js
{
  "message": "Material updated",
  "material": {
    "name": "PLA update",
    "type": "PLA",
    "filamentDiameter": 1750,
    "temperature": 195,
    "firstLayersTemperature": 200,
    "bedTemperature": 50,
    "firstLayersBedTemperature": 60,
    "feedrate": null,
    "createdBy": 2,
    "createdAt": "2015-10-28T15:43:34.281Z",
    "updatedAt": "2015-10-28T17:06:50.540Z",
    "id": 3
  }
}
```

### `DELETE` /db/materials/:id
**Description:** Delete a material.

**Response:**

```js
{
	"message": "Material deleted"
}
```
