### `GET` /db/sliceprofiles
**Description:** Get all sliceprofiles of user.

**Scope:** resource.read

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:**

```js
[
  {
    "createdBy": 2,
    "name": "New Sliceprofile",
    "settings": {
      "bottom": {
        "layerHeight": 200,
        "cutOff": 0,
        "speed": 15,
        "solid": true,
        "numberOfLayers": 3,
        "layerDelay": 0,
        "firstLayersWidthFactor": 120
      },
      "brim": {
        "lines": 10
      },
      "fan": {
        "fullSpeedLayer": 10,
        "min": 40,
        "max": 60,
        "minimalSeconds": 42,
        "smart": false,
        "factor": 20
      },
      "gcode": {
        "changeLayerGcode": [],
        "customGcode": "",
        "repeatEvery": 0
      },
      "infill": {
        "customPatternSize": "1000 1000",
        "customPattern": [
          "1000,0 500,1000 0,0"
        ],
        "amount": 20,
        "overlap": 15,
        "pattern": "INFILL_AUTOMATIC",
        "angle": 0
      },
      "layers": {
        "layerHeight": 220,
        "numberOutlines": 4,
        "spiralize": false,
        "simpleMode": false,
        "layerCoolingTime": 0,
        "firstLayersAmount": 100,
        "solidLayers": 0,
        "sequentialMode": false,
        "wipeTowerSize": 0
      },
      "movement": {
        "maxFactor": 0,
        "minFactor": 60,
        "firstLayersWithFactor": 125,
        "infillSpeed": 50,
        "oozeShield": false,
        "printSpeed": 50,
        "travelSpeed": 50,
        "innerWallSpeed": 30,
        "outerWallSpeed": 20,
        "combing": false,
        "speedupLayers": 1,
        "smart": false,
        "minimalSeconds": 0,
        "maximalSeconds": 25
      },
      "multiextrusion": {
        "dualOverlap": 150,
        "preSwitchCode": [],
        "postSwitchCode": []
      },
      "raft": {
        "airGap": 220,
        "baseLineWith": 1000,
        "baseThickness": 300,
        "extraMargin": 5000,
        "interfaceLineWidth": 400,
        "interfaceThickness": 270,
        "surfaceLayers": 2,
        "baseLineWidth": 1,
        "baseSpeed": 1,
        "firstLayerAirGap": 0,
        "surfaceThickness": 0,
        "surfaceLineWidth": 1,
        "surfaceSpeed": 1,
        "fanSpeed": 1
      },
      "retraction": {
        "zHop": 0,
        "amount": 1000,
        "speed": 10,
        "extruderSwitch": 16500,
        "minimalDistance": 500,
        "minimalExtrusionBeforeRetraction": 5
      },
      "skin": {
        "upSkinCount": 3,
        "downskindCount": 3,
        "downSkinSpeed": 30,
        "upSkinSpeed": 30,
        "infillOverlap": 20,
        "infillAmount": 90,
        "skin": true
      },
      "skirt": {
        "lineCount": 1,
        "minLength": 250000,
        "distance": 3000,
        "minLenght": 0
      },
      "support": {
        "supportEverywhere": false,
        "supportPlatform": false,
        "supportModel": false,
        "activationAngle": 45,
        "amount": 30,
        "XYDistance": 700,
        "ZDistance": 50,
        "pattern": 1,
        "orientationAngle": 0,
        "wallDistance": 1000
      },
      "top": {
        "solid": true,
        "numberOfLayers": 3,
        "layerHeight": 200
      }
    },
    "tags": null,
    "createdAt": "2015-10-22T16:15:44.507Z",
    "updatedAt": "2015-10-22T16:15:44.508Z",
    "id": 1
  }
]
```

### `GET` /db/sliceprofiles/:id
**Description:** Get a single sliceprofile.

**Scope:** resource.read

**Response:**

```js
{
    "createdBy": 2,
    "name": "New Sliceprofile",
    "settings": {
      "bottom": {
        "layerHeight": 200,
        "cutOff": 0,
        "speed": 15,
        "solid": true,
        "numberOfLayers": 3,
        "layerDelay": 0,
        "firstLayersWidthFactor": 120
      },
      "brim": {
        "lines": 10
      },
      "fan": {
        "fullSpeedLayer": 10,
        "min": 40,
        "max": 60,
        "minimalSeconds": 42,
        "smart": false,
        "factor": 20
      },
      "gcode": {
        "changeLayerGcode": [],
        "customGcode": "",
        "repeatEvery": 0
      },
      "infill": {
        "customPatternSize": "1000 1000",
        "customPattern": [
          "1000,0 500,1000 0,0"
        ],
        "amount": 20,
        "overlap": 15,
        "pattern": "INFILL_AUTOMATIC",
        "angle": 0
      },
      "layers": {
        "layerHeight": 220,
        "numberOutlines": 4,
        "spiralize": false,
        "simpleMode": false,
        "layerCoolingTime": 0,
        "firstLayersAmount": 100,
        "solidLayers": 0,
        "sequentialMode": false,
        "wipeTowerSize": 0
      },
      "movement": {
        "maxFactor": 0,
        "minFactor": 60,
        "firstLayersWithFactor": 125,
        "infillSpeed": 50,
        "oozeShield": false,
        "printSpeed": 50,
        "travelSpeed": 50,
        "innerWallSpeed": 30,
        "outerWallSpeed": 20,
        "combing": false,
        "speedupLayers": 1,
        "smart": false,
        "minimalSeconds": 0,
        "maximalSeconds": 25
      },
      "multiextrusion": {
        "dualOverlap": 150,
        "preSwitchCode": [],
        "postSwitchCode": []
      },
      "raft": {
        "airGap": 220,
        "baseLineWith": 1000,
        "baseThickness": 300,
        "extraMargin": 5000,
        "interfaceLineWidth": 400,
        "interfaceThickness": 270,
        "surfaceLayers": 2,
        "baseLineWidth": 1,
        "baseSpeed": 1,
        "firstLayerAirGap": 0,
        "surfaceThickness": 0,
        "surfaceLineWidth": 1,
        "surfaceSpeed": 1,
        "fanSpeed": 1
      },
      "retraction": {
        "zHop": 0,
        "amount": 1000,
        "speed": 10,
        "extruderSwitch": 16500,
        "minimalDistance": 500,
        "minimalExtrusionBeforeRetraction": 5
      },
      "skin": {
        "upSkinCount": 3,
        "downskindCount": 3,
        "downSkinSpeed": 30,
        "upSkinSpeed": 30,
        "infillOverlap": 20,
        "infillAmount": 90,
        "skin": true
      },
      "skirt": {
        "lineCount": 1,
        "minLength": 250000,
        "distance": 3000,
        "minLenght": 0
      },
      "support": {
        "supportEverywhere": false,
        "supportPlatform": false,
        "supportModel": false,
        "activationAngle": 45,
        "amount": 30,
        "XYDistance": 700,
        "ZDistance": 50,
        "pattern": 1,
        "orientationAngle": 0,
        "wallDistance": 1000
      },
      "top": {
        "solid": true,
        "numberOfLayers": 3,
        "layerHeight": 200
      }
    },
    "tags": null,
    "createdAt": "2015-10-22T16:21:21.125Z",
    "updatedAt": "2015-10-22T16:21:21.125Z",
    "id": 2
}
```

### `POST` /db/sliceprofiles
**Description:** Create a sliceprofile.

**Scope:** resource.write

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the sliceprofile |
| settings | Object | All the settings in the sliceprofile (see slicer reference) |
| tags | Array | Tags to identify sliceprofile for future use |

**Response:**

```js
{
	"message": "Sliceprofile created",
	"sliceProfile": { SLICEPROFILE_OBJECT }
}
```

### `PUT` /db/sliceprofiles/:id
**Description:** Update a sliceprofile.

**Scope:** resource.write

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the sliceprofile |
| settings | Object | All the settings in the sliceprofile (see slicer reference) |
| tags | Array | Tags to identify sliceprofile for future use |

**Response:**

```js
{
	"message": "Sliceprofile updated",
	"sliceProfile": { SLICEPROFILE_OBJECT }
}
```

### `DELETE` /db/sliceprofiles/:id
**Description:** Delete a sliceprofile.

**Scope:** resource.write

**Response:**

```js
{
	"message": "Sliceprofile deleted"
}
```
