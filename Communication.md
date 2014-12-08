There are 2 types of communication possible:

1. Real time via web sockets
2. Static via a JSON api

## Realtime
As a dashboard, the following channels are available to write to printspot-core:
* dashboard_push_printer_gcode (code)
* dashboard_push_printer_home
* dashboard_push_printer_jog (axis, dist)
* dashboard_push_printer_start (printjobID, hash)
* dashboard_push_printer_pause
* dashboard_push_printer_resume
* dashboard_push_printer_stop
* dashboard_push_printer_temp_ext (temp, extnr)
* dashboard_push_printer_temp_bed (temp)
* dashboard_push_printer_lcd_message (message)
* dashboard_push_printer_extrude (dist, extnr)
* dashboard_push_printer_retract (dist, extnr)
* dashboard_push_printer_fan (fannr, speed)
* dashboard_push_printer_reconnect
* dashboard_push_printer_autolevel,
* dashboard_push_printer_door_open (nectar only)
* dashboard_push_printer_door_close (nectar only)
* dashboard_push_software_version (ask for driver software version)

The core sends message back via these channels:
* client_push_printer_status (a lot of status info about the printer and driver)
* client_push_printer_finished (printer hash finished printing)
* client_push_software_version (driver software version)
* client_push_printer_connect (printer connected)
* client_push_printer_disconnect (printer disconnected)
* client_push_printer_error (driver error)
* client_push_notification (general notification)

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
- POST /slicing
- POST /addtoqueue