### `GET` /printer
**Description:** Get a list of connected printers and their current status. We identify multiple printers based on the port they're connected to (so we can send commands to multiple printers at the same time, although you have to know which type of printer is connected to a port).

**Response:**

``` json
{
  "tty.usbmodem1411": {
    "extruders": [
      {
        "id": 0,
        "temp": 25,
        "targetTemp": 0
      }
    ],
    "bed": {
      "temp": 0,
      "targetTemp": 0
    },
    "port": "/dev/tty.usbmodem1411",
    "status": "online",
    "timeStarted": "",
    "timeNow": "",
    "baudrate": 250000,
    "queueItemId": 0,
    "progress": 0
  }
}
```

### `GET` /printer/:port/commands
**Description:** Get a list of commands.

**Response:**

``` json
{
  "home": [
    "G28"
  ],
  "home_x": [
    "G28 X"
  ],
  "home_y": [
    "G28 Y"
  ],
  "home_z": [
    "G28 Z"
  ],
  "jog": [
    "G91",
    "G21",
    "G1 _axis_ _dist_"
  ],
  "extrude": [
    "T_extnr_ ",
    "G91",
    "G21",
    "G1 E _dist_"
  ],
  "retract": [
    "T_extnr_ ",
    "G91",
    "G21",
    "G1 E _dist_"
  ],
  "lcd_message": [
    "M117                     _msg_"
  ],
  "temp_bed": [
    "M140 S_temp_"
  ],
  "temp_extruder": [
    "T_extnr_",
    "M104 S_temp_"
  ],
  "power_on": [
    "M80"
  ],
  "power_off": [
    "M81"
  ],
  "stop_all": [
    "M112"
  ],
  "fan_on": [
    "M106"
  ],
  "fan_off": [
    "M107"
  ],
  "gcode": [
    "_gcode_"
  ]
}
```

### `GET` /printer/:port/status
**Description:** Get the printer status.

**Response:**

``` json
{
  "extruders": [
    {
      "id": 0,
      "temp": 25,
      "targetTemp": 0
    }
  ],
  "bed": {
    "temp": 0,
    "targetTemp": 0
  },
  "port": "/dev/tty.usbmodem1411",
  "status": "online",
  "timeStarted": "",
  "timeNow": "",
  "baudrate": 250000,
  "queueItemId": 0,
  "progress": 0
}
```

### `GET` /printer/:port/start
**Description:** Start a new print on printer connected to this port.

**Parameters:** 

| **name** | **type** | **details** |
|:---|:---|:---|
| queueItem | Int | ID of the queueItem to print |

**Response:**

``` json
{
  "message": "Printer starting"
}
```

Response when no printer is connected to the specified port. The HTTP response code will be 500.
```
{
  "message": "No printer connected on this port"
}
```

### `GET` /printer/:port/stop
**Description:** Stop the current print (cannot resume anymore!).

**Response:**

``` json
{
  "message": "Printer stopping"
}
```

### `GET` /printer/:port/pause
**Description:** Pause the current print.

**Response:**

``` json
{
  "message": "Printer pausing"
}
```

### `GET` /printer/:port/resume
**Description:** Resume the current print.

**Response:**

``` json
{
  "message": "Printer resuming"
}
```

### `GET` /printer/:port/:command
**Description:** Send a single gcode command to a printer. See the list of possible commands above.

**Response:**

``` json
{
  "message": "Running command"
}
```