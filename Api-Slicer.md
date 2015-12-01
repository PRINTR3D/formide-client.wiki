### `GET` /slicer/reference
**Description:** The the currently used reference file (the file that contains all the input parameters and their properties).

**Response:**

```
{ REFERENCE_FILE }
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).

### `POST` /slicer/slice
**Description:** Send a slice request to the cloud slicer. The cloud slicer works with pub/sub queues and the slicer output will be logged in the database when it's done slicing.

**Scope:** resource.write

**Parameters:** The content type header should be `application/json`

| **name** | **type** | **details** |
|:---|:---|:---|
| files | Array | IDs of the files to slice |
| sliceProfile | String | ID of the sliceprofile to use |
| materials | Array | IDs of the material settings to use |
| printer | String | ID of the printer settings to use |
| settings | Object | Object that contains information about slice settings (see example) |

**Example request:**

```json
{
    "files": [1],
    "sliceProfile": 1,
    "materials": [1],
    "printer": 1,
    "settings": {
        "brim": {
            "use": false
        },
        "raft": {
            "use": false
        },
        "support": {
            "use": false
        },
        "skirt": {
            "use": false
        },
        "fan": {
            "use": true,
            "speed": 100
        },
        "override": {
            "layers": {
                "layerHeight": 100
            }
        },
        "files": [
            {
                "id": 1,
                "extruder": 0,
                "position": {
                    "x": 100000,
                    "y": 100000,
                    "z": 20000
                },
                "rotation": {
                    "x": 0,
                    "y": 0,
                    "z": 0
                },
                "scale": {
                    "x": 1,
                    "y": 1,
                    "z": 1
                }
            }
        ]
    }
}
```

**Response:**

```js
{
    "printJob": {
        "files": [
            { FILE }
        ],
        "materials": [
            { MATERIAL }
        ],
        "createdBy": {
            "createdAt": "2015-10-15T14:33:08.646Z",
            "updatedAt": "2015-10-27T21:40:06.127Z",
            "id": 2,
            "email": "admin@local"
        },
        "printer": { PRINTER },
        "sliceProfile": { SLICEPROFILE },
        "sliceFinished": false,
        "sliceSettings": {
            "brim": {
                "use": false
            },
            "raft": {
                "use": false
            },
            "support": {
                "use": false
            },
            "skirt": {
                "use": false
            },
            "fan": {
                "use": true
            },
            "bed": {
                "use": false
            },
            "override": {
                "layers": {
                    "layerHeight": 100
                }
            },
            "files": [{
                "id": 0,
                "position": {
                    "x": 0,
                    "y": 0,
                    "z": 0
                },
                "rotation": {
                    "x": 0,
                    "y": 0,
                    "z": 0
                },
                "scale": {
                    "x": 1,
                    "y": 1,
                    "z": 1
                },
                "extruder": 0
            }]
        },
        "sliceMethod": "cloud",
        "responseId": "22d04c1d-d3b5-4a51-b3b8-85a93cf22535",
        "createdAt": "2015-10-27T23:38:18.892Z",
        "updatedAt": "2015-10-27T23:38:20.334Z",
        "id": 23,
        "sliceRequest": { SLICEREQUEST }
    }
}
```

For more information about slice settings, please visit [developers.formide.com/#/docs/katana](https://developers.formide.com/#/docs/katana/).