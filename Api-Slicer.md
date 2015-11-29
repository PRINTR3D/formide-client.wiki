### `GET` /slicer/reference
**Description:** The the currently used reference file (the file that contains all the input parameters and their properties).

**Response:**

```
{ REFERENCE_FILE_OBJECT }
```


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
        "files": [{
            "createdBy": 2,
            "client": 626,
            "hash": "56ff191a-0a23-43f2-a38f-597a1f79764e",
            "prettyname": "table_thingy.stl",
            "filename": "table_thingy.stl",
            "filetype": "text/stl",
            "filesize": "0",
            "public": false,
            "downloads": "0",
            "createdAt": "2015-10-20T14:48:31.510Z",
            "updatedAt": "2015-10-20T14:48:31.512Z",
            "id": 2
        }],
        "materials": [{
            "name": "PLA (1.75)",
            "type": "PLA",
            "filamentDiameter": 1750,
            "temperature": 190,
            "firstLayersTemperature": 200,
            "bedTemperature": 50,
            "firstLayersBedTemperature": 60,
            "feedrate": 100,
            "public": false,
            "tags": null,
            "createdBy": 2,
            "preset": false,
            "createdAt": "2015-10-22T15:17:37.652Z",
            "updatedAt": "2015-10-22T15:17:37.652Z",
            "id": 2
        }],
        "createdBy": {
            "username": "chris",
            "createdAt": "2015-10-15T14:33:08.646Z",
            "updatedAt": "2015-10-27T21:40:06.127Z",
            "id": 2,
            "avatar": "7f9ea724-64fe-4759-acf0-bf2bcceb70a5",
            "google": {
                "id": "101081757596816207144",
                "accessToken": "ya29.GQLhENVkEnJVS3doejUMQM35aAv3RYXzpRKkJakTbEWH7npwkBRVX7sKZYzxh-8q5dYWz2g"
            }
        },
        "printer": {
            "name": "Test Printer",
            "bed": {
                "heated": true,
                "x": 200,
                "y": 200,
                "z": 200
            },
            "axis": {
                "x": 1,
                "y": 1,
                "z": 1
            },
            "extruders": [{
                "id": 0,
                "name": "extruder1",
                "nozzleSize": 400
            }],
            "port": null,
            "device": 1,
            "baudrate": null,
            "gcodeFlavour": "GCODE_FLAVOR_REPRAP",
            "startGcode": [],
            "endGcode": [],
            "parent": 2,
            "createdBy": 2,
            "public": false,
            "type": "fdm",
            "downloads": "0",
            "preset": false,
            "createdAt": "2015-10-20T18:17:26.035Z",
            "updatedAt": "2015-10-20T18:17:26.035Z",
            "id": 1
        },
        "sliceProfile": {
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
                    "repeatEvery": 0,
                    "gcodeFlavour": "GCODE_FLAVOR_REPRAP",
                    "startGcode": [],
                    "endGcode": []
                },
                "infill": {
                    "customPatternSize": "1000 1000",
                    "customPattern": ["1000,0 500,1000 0,0"],
                    "amount": 20,
                    "overlap": 15,
                    "pattern": "INFILL_AUTOMATIC",
                    "angle": 0
                },
                "layers": {
                    "layerHeight": 100,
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
                    "skin": true,
                    "downSkinCount": 3
                },
                "top": {
                    "solid": true,
                    "numberOfLayers": 3,
                    "layerHeight": 200
                },
                "version": "1.0.5",
                "responseId": "22d04c1d-d3b5-4a51-b3b8-85a93cf22535",
                "bed": {
                    "xlength": 200000,
                    "ylength": 200000,
                    "zlength": 200000,
                    "temperature": 0,
                    "firstLayersTemperature": 0
                },
                "model": [{
                    "hash": "56ff191a-0a23-43f2-a38f-597a1f79764e",
                    "bucketIn": "formide-modelfiles",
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
                    "extruder": 0,
                    "settings": 0
                }],
                "extruders": [{
                    "name": "extruder1",
                    "material": "PLA",
                    "nozzleSize": 400,
                    "temperature": 190,
                    "firstLayersTemperature": 200,
                    "filamentDiameter": 1750,
                    "feedrate": 100
                }],
                "bucketOut": "formide-gcode"
            },
            "public": false,
            "tags": null,
            "preset": false,
            "createdAt": "2015-10-22T16:22:37.614Z",
            "updatedAt": "2015-10-27T23:38:20.303Z",
            "id": 3,
            "version": "1.0.5"
        },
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
        "sliceRequest": {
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
                "repeatEvery": 0,
                "gcodeFlavour": "GCODE_FLAVOR_REPRAP",
                "startGcode": [],
                "endGcode": []
            },
            "infill": {
                "customPatternSize": "1000 1000",
                "customPattern": ["1000,0 500,1000 0,0"],
                "amount": 20,
                "overlap": 15,
                "pattern": "INFILL_AUTOMATIC",
                "angle": 0
            },
            "layers": {
                "layerHeight": 100,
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
                "skin": true,
                "downSkinCount": 3
            },
            "top": {
                "solid": true,
                "numberOfLayers": 3,
                "layerHeight": 200
            },
            "version": "1.0.5",
            "responseId": "22d04c1d-d3b5-4a51-b3b8-85a93cf22535",
            "bed": {
                "xlength": 200000,
                "ylength": 200000,
                "zlength": 200000,
                "temperature": 0,
                "firstLayersTemperature": 0
            },
            "model": [{
                "hash": "56ff191a-0a23-43f2-a38f-597a1f79764e",
                "bucketIn": "formide-modelfiles",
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
                "extruder": 0,
                "settings": 0
            }],
            "extruders": [{
                "name": "extruder1",
                "material": "PLA",
                "nozzleSize": 400,
                "temperature": 190,
                "firstLayersTemperature": 200,
                "filamentDiameter": 1750,
                "feedrate": 100
            }],
            "bucketOut": "formide-gcode"
        }
    },
    "pubsub": ["2361016582382"]
}
```
