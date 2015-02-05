## System overview
![diagram](https://lh3.googleusercontent.com/ZFEzoLBjqxodmrG8ZaoBPgFDKTX3BGybaAUyP-5B08wsQ7hsWU00GW1Wx0VKDOZmXHhdZvZxszI=w1256-h595)

There are 2 types of communication possible:

1. Websocket API
2. HTTP API
3. TCP (comm. with printer drivers)

## Realtime
The following channels are pushed by printspot-core to the printer driver.

###### gcode
```
{
    "type": "gcode",
    "data": {
        "code": "G100"
    }
}
```

###### home
```
{
    "type": "home",
    "data": {}
}
```

###### jog
```
{
    "type": "jog",
    "data": {
        "axis": "x",
        "dist": 100
        "distmode": "mm"
    }
}
```

###### start
```
{
    "type": "start",
    "data": {
        "printjobID": 1,
        "hash": "/absolute/path/to/file/RANDOMHASH"
    }
}
```

###### pause
```
{
    "type": "pause",
    "data": {}
}
```

###### resume
```
{
    "type": "resume",
    "data": {}
}
```

###### stop
```
{
    "type": "stop",
    "data": {}
}
```

###### temp_extruder
```
{
    "type": "temp_extruder",
    "data": {
        "temp": 210,
        "extnr": 0
    }
}
```

###### temp_bed
```
{
    "type": "temp_bed",
    "data": {
        "temp": 50
    }
}
```

###### lcd_message
```
{
    "type": "lcd_message",
    "data": {
        "message": "I'M ON LCD!"
    }
}
```

###### extrude
```
{
    "type": "extrude",
    "data": {
        "dist": 100,
        "extnr": 0
    }
}
```

###### retract
```
{
    "type": "retract",
    "data": {
        "dist": 100,
        "extnr": 0
    }
}
```

###### fan
```
{
    "type": "fan",
    "data": {
        "fannr": 0,
        "speed": 100
    }
}
```

###### reconnect
```
{
    "type": "reconnect",
    "data": {}
}
```

###### autolevel
```
{
    "type": "autolevel",
    "data": {}
}
```

###### door_open (nectar only)
```
{
    "type": "door_open",
    "data": {}
}
```

###### door_close (nectar only)
```
{
    "type": "door_close",
    "data": {}
}
```

The following channels are pushed by the driver to printspot-core
###### status (push status of the printer, preferably every 1 or 2 seconds)
```
{
    "type": "status",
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

###### finished
```
{
    "type": "finished",
    "data": {
        "printjobID": 1
    }
}
```

###### error (driver error)
```
{
    "type": "error",
    "data": {
        "code": 404,
        "message": "printer not found"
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