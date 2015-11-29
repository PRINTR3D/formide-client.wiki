### `GET` /db/printjobs
**Description:** Get all printjobs of user.

**Scope:** resource.read

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:**

```js
[
  {
    "files": [
      { FILE_OBJECT }
    ],
    "materials": [
      { MATERIAL_OBJECT }
    ],
    "createdBy": 2,
    "printer": { PRINTER_OBJECT },
    "sliceProfile": { SLICEPROFILE_OBJECT },
    "sliceFinished": true,
    "sliceSettings": { SLICE_SETTINGS_USED },
    "sliceMethod": "cloud",
    "responseId": "b67a7c59-f73b-437c-88cd-26619beefe7b",
    "createdAt": "2015-10-28T19:53:25.221Z",
    "updatedAt": "2015-10-28T19:53:37.673Z",
    "id": 27,
    "sliceRequest": { SLICE_REQUEST_AS_SENT_TO_SLICER },
    "sliceResponse": {
      "mode": "gcode",
      "hash": "DHivHLgkvmO60qEYD40ii987JYzaVzX23tGRhkM4c6HPPgsJVP",
      "responseId": "b67a7c59-f73b-437c-88cd-26619beefe7b",
      "version": "1.0.5",
      "amount": 2413,
      "time": 2413,
      "totalTime": 8696,
      "steps": [
        {
          "stepName": "Parse slice request",
          "stepTime": 0,
          "message": "Finished parsing",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Loading volumes",
          "stepTime": 0,
          "message": "Loaded 1 volumes.",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Transforming input volumes",
          "stepTime": 4,
          "message": "Available volumes: 1",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Create Regions",
          "stepTime": 0,
          "message": "Volume 0, Region bottom: 3 layers, Region default_copy_600_to_14488: 138 layers, Region top: 3 layers, Total layers: 144.",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Create slices",
          "stepTime": 125,
          "message": "Volume 0: created 144",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Create layer parts",
          "stepTime": 9,
          "message": "",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Calculate infill line distances",
          "stepTime": 0,
          "message": "Calculated infill line distances",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Generate insets",
          "stepTime": 150,
          "message": "",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Generate skins",
          "stepTime": 125,
          "message": "",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Add brim, raft and skirt",
          "stepTime": 0,
          "message": "Added brim",
          "success": true,
          "code": 0
        },
        {
          "stepName": "Add layers to gcode",
          "stepTime": 180,
          "message": "",
          "success": true,
          "code": 0
        }
      ]
    }
  }
]
```
