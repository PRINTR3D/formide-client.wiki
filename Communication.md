## System overview
![diagram](https://lh3.googleusercontent.com/ZFEzoLBjqxodmrG8ZaoBPgFDKTX3BGybaAUyP-5B08wsQ7hsWU00GW1Wx0VKDOZmXHhdZvZxszI=w1256-h595)

There are 2 types of communication possible:

1. Real time via web sockets
2. Static via a JSON api

## Realtime
The following channels will be pushed by the core to the client driver software

###### dashboard_push_printer_gcode
```
{
    "type": "dashboard_push_printer_gcode",
    "data": {
        "code": "G100"
    }
}
```

###### dashboard_push_printer_home
```
{
    "type": "dashboard_push_printer_home",
    "data": {}
}
```

###### dashboard_push_printer_jog
```
{
    "type": "dashboard_push_printer_jog",
    "data": {
        "axis": "x",
        "dist": 100
    }
}
```

###### dashboard_push_printer_start
```
{
    "type": "dashboard_push_printer_start",
    "data": {
        "printjobID": 1,
        "hash": "/home/printspot/files/gcode/RANDOMHASH"
    }
}
```

###### dashboard_push_printer_pause
```
{
    "type": "dashboard_push_printer_pause",
    "data": {}
}
```

###### dashboard_push_printer_resume
```
{
    "type": "dashboard_push_printer_resume",
    "data": {}
}
```

###### dashboard_push_printer_stop
```
{
    "type": "dashboard_push_printer_stop",
    "data": {}
}
```

###### dashboard_push_printer_temp_ext
```
{
    "type": "dashboard_push_printer_temp_ext",
    "data": {
        "temp": 210,
        "extnr": "extruder0"
    }
}
```

###### dashboard_push_printer_temp_bed (temp)
```
{
    "type": "dashboard_push_printer_temp_bed",
    "data": {
        "temp": 50
    }
}
```

###### dashboard_push_printer_lcd_message
```
{
    "type": "dashboard_push_printer_lcd_message",
    "data": {
        "message": "I'M ON LCD!"
    }
}
```

###### dashboard_push_printer_extrude
```
{
    "type": "dashboard_push_printer_extrude",
    "data": {
        "dist": 100,
        "extnr": "extruder0"
    }
}
```

###### dashboard_push_printer_retract
```
{
    "type": "dashboard_push_printer_retract",
    "data": {
        "dist": 100,
        "extnr": "extruder0"
    }
}
```

###### dashboard_push_printer_fan
```
{
    "type": "dashboard_push_printer_fan",
    "data": {
        "fannr": 0,
        "speed": 100
    }
}
```

###### dashboard_push_printer_reconnect
```
{
    "type": "dashboard_push_printer_reconnect",
    "data": {}
}
```

###### dashboard_push_printer_autolevel
```
{
    "type": "dashboard_push_printer_autolevel",
    "data": {}
}
```

###### dashboard_push_printer_door_open (nectar only)
```
{
    "type": "dashboard_push_printer_door_open",
    "data": {}
}
```

###### dashboard_push_printer_door_close (nectar only)
```
{
    "type": "dashboard_push_printer_door_close",
    "data": {}
}
```

###### dashboard_push_software_version (ask for driver software version)
```
{
    "type": "dashboard_push_software_version",
    "data": {}
}
```

The driver should send the following channels back to the core
###### client_push_printer_status (push status of the printer, preferably every 1 or 2 seconds)
```
{
    "type": "client_push_printer_status",
    "data": {
        "status": "printing",
        "progress": 45,
	"printjobID": 1,
	"extruders":
	[
	    {
	        "name": "beehead_extruder1",
		"temp": 177,
		"targettemp": 195,
		"filament":
		{
		    "material": 0,
		    "currentLength": 1000,
		    "totalLength": 3000,
		    "red": 0,
		    "green": 0,
		    "blue": 255
		}
	    },
	    {
	        "name": "beehead_extruder2",
		"temp": 49,
		"targettemp": 210,
		"filament":
		{
		    "material": 0,
		    "currentLength": 1000,
		    "totalLength": 3000,
		    "red": 34,
		    "green": 157,
		    "blue": 145
	        }
	    }
	],
	"bed":
	{
	    "temp": 45,
	    "targettemp": 50
        }
    }
}
```

###### client_push_printer_finished (printer hash finished printing)
```
{
    "type": "client_push_printer_finished",
    "data": {}
}
```

###### client_push_software_version (driver software version)
```
{
    "type": "client_push_software_version",
    "data": {
        "version": 0.4.0
    }
}
```

###### client_push_printer_connect (printer connected)
```
{
    "type": "client_push_printer_connect",
    "data": {}
}
```

###### client_push_printer_disconnect (printer disconnected)
```
{
    "type": "client_push_printer_disconnect",
    "data": {}
}
```

###### client_push_printer_error (driver error)
```
{
    "type": "client_push_printer_disconnect",
    "data": {
        "code": 100,
        "message": "printer not found"
    }
}
```

###### client_push_notification (general notification to show up in interface)
```
{
    "type": "client_push_notification",
    "data": {
        "message": "This is the notification message"
    }
}
```

## Static

#### sliceprofiles
- GET /api/sliceprofiles
- GET /api/sliceprofiles/:id
- PUT /api/sliceprofiles
- POST /api/sliceprofiles/:id
- DELETE /api/sliceprofiles/:id

#### printjobs
- GET /api/printjobs
- GET /api/printjobs/:id
- PUT /api/printjobs
- POST /api/printjobs/:id
- DELETE /api/printjobs/:id

#### materials
- GET /api/materials
- GET /api/materials/:id
- PUT /api/materials
- POST /api/materials/:id
- DELETE /api/materials/:id

#### printers
- GET /api/printers
- GET /api/printers/:id
- PUT /api/printers
- POST /api/printers/:id
- DELETE /api/printers/:id

#### users
- GET /api/users
- GET /api/users/:id
- PUT /api/users
- POST /api/users/:id
- DELETE /api/users/:id

#### modelfiles
- GET /api/modelfiles
- GET /api/modelfiles/:id
- PUT /api/modelfiles
- POST /api/modelfiles/:id
- DELETE /api/modelfiles/:id

#### queue
- GET /api/queue
- GET /api/queue/:id
- DELETE /api/queue/:id

#### session
- POST /login
- POST /logout
- GET /session

#### slicing and queue
- GET /getqueue (queue items including modelfile and printjob relationships)
- POST /slicing
- POST /addtoqueue