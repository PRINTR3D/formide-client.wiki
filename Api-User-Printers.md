### `GET` /db/printers
**Description:** Get a list of user printers. When a printer is based on a preset, the `parent` property is populated with another printer object.

**Response:**

```js
[
	{
		"createdBy": 2,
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
		"baudrate": null,
		"gcodeFlavour": "GCODE_FLAVOR_REPRAP",
		"startGcode": [],
		"endGcode": [],
		"type": "fdm",
		"createdAt": "2015-10-20T18:17:26.035Z",
		"updatedAt": "2015-10-20T18:17:26.035Z",
		"id": 1
	}
]
```

### `GET` /db/printers/:id
**Description:** Get a single user printer. When a printer is based on a preset, the `parent` property is populated with another printer object. Preset materials and slice profiles from the parent are also in the parent object.

**Response:**

```js
{
	"createdBy": 2,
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
	"baudrate": null,
	"gcodeFlavour": "GCODE_FLAVOR_REPRAP",
	"startGcode": [],
	"endGcode": [],
	"type": "fdm",
	"createdAt": "2015-10-20T18:17:26.035Z",
	"updatedAt": "2015-10-20T18:17:26.035Z",
	"id": 1
}
```

### `POST` /db/printers
**Description:** Create a new printer.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the new printer. |
| bed | Object | Object that contains information about printbed. |
| bed.x | Int | X size of the bed. |
| bed.y | Int | Y size of the bed. |
| bed.z | Int | Z size of the bed. |
| bed.heated | Boolean | Whether the printer has a heated bed or not. |
| axis | Object | Object containing axis direction information. |
| axis.x | Int | X axis direction, can be 1 or -1. |
| axis.y | Int | Y axis direction, can be 1 or -1. |
| axis.z | Int | Z axis direction, can be 1 or -1. |
| extruders | Array | Array containing extruder objects. |
| extruders[n].id | Int | ID of the extruder (usually the array index of the extruder in the firmware). |
| extruders[n].name | String | Name of the extruder for reference (i.e. 'support extruder'). |
| extruders[n].nozzleSize | Int | Nozzle size in microns (usually 300 to 500 microns). |
| port | String | The USB/serial port that the printer is connected to. |
| baudrate | Int | The baudrate of the printer. Purely for reference, we autodetect the baudrate in the driver. |
| gcodeFlavour | String | Gcode flavour to use when slicing for this printer. Allowed values are: GCODE_FLAVOR_REPRAP, GCODE_FLAVOR_ULTIGCODE, GCODE_FLAVOR_MAKERBOT, GCODE_FLAVOR_BFB, GCODE_FLAVOR_MACH3, GCODE_FLAVOR_REPRAP_VOLUMATRIC, GCODE_FLAVOR_LINUXCNC. Check the Katana documentation for more details on these. |
| startGcode | Array | Array of start gcodes to insert when slicing. |
| endGcode | Array | Array of end gcodes to insert when slicing. |

**Response:**

```js
{
	"message": "Printer created",
	"printer": { PRINTER_OBJECT }
}
```

### `PUT` /db/printers
**Description:** Update printer settings.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| name | String | Name of the new printer. |
| bed | Object | Object that contains information about printbed. |
| bed.x | Int | X size of the bed. |
| bed.y | Int | Y size of the bed. |
| bed.z | Int | Z size of the bed. |
| bed.heated | Boolean | Whether the printer has a heated bed or not. |
| axis | Object | Object containing axis direction information. |
| axis.x | Int | X axis direction, can be 1 or -1. |
| axis.y | Int | Y axis direction, can be 1 or -1. |
| axis.z | Int | Z axis direction, can be 1 or -1. |
| extruders | Array | Array containing extruder objects. |
| extruders[n].id | Int | ID of the extruder (usually the array index of the extruder in the firmware). |
| extruders[n].name | String | Name of the extruder for reference (i.e. 'support extruder'). |
| extruders[n].nozzleSize | Int | Nozzle size in microns (usually 300 to 500 microns). |
| port | String | The USB/serial port that the printer is connected to. |
| baudrate | Int | The baudrate of the printer. Purely for reference, we autodetect the baudrate in the driver. |
| gcodeFlavour | String | Gcode flavour to use when slicing for this printer. Allowed values are: GCODE_FLAVOR_REPRAP, GCODE_FLAVOR_ULTIGCODE, GCODE_FLAVOR_MAKERBOT, GCODE_FLAVOR_BFB, GCODE_FLAVOR_MACH3, GCODE_FLAVOR_REPRAP_VOLUMATRIC, GCODE_FLAVOR_LINUXCNC. Check the Katana documentation for more details on these. |
| startGcode | Array | Array of start gcodes to insert when slicing. |
| endGcode | Array | Array of end gcodes to insert when slicing. |

**Response:**

```js
{
	"message": "Printer updated",
	"printer": { PRINTER_OBJECT }
}
```

### `DELETE` /db/printers
**Description:** Delete a printer.

**Response:**

```js
{
	"message": "Printer deleted"
}
```
