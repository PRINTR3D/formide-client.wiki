### `GET` /printer
**Description:** Get a list of connected printers and their current status. We identify multiple printers based on the port they're connected to (so we can send commands to multiple printers at the same time, although you have to know which type of printer is connected to a port).

**Response:**

```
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
    "printJobId": 0,
    "progress": 0
  }
}
```

### `GET` /printer/:port/commands
**Description:** Get a list of commands.

**Response:**

```

```

### `GET` /printer/:port/status
**Description:** Get the printer status.

### `GET` /printer/:port/start
**Description:** Start a new print on printer connected to this port.

### `GET` /printer/:port/stop
**Description:** Stop the current print (cannot resume anymore!).

### `GET` /printer/:port/pause
**Description:** Pause the current print.

### `GET` /printer/:port/resume
**Description:** Resume the current print.

### `GET` /printer/:port/:command
**Description:** Send a single gcode command to a printer.