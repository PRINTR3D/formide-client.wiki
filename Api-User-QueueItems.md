In order to send a printJob to a printer (aka print a printJob), you have to add it to the print queue for that printer. The queue gives you the option to put multiple printJobs in the queue, and even to have multiple users adding items to the queue. We copy the whole printJob model to the queueItem so the data can be accessed locally and via FORMIDE's cloud api as well without needing related models.

### `GET` /db/queue
**Description:** Get the queue (for all printers or a specific printer).

**Parameters:** To get the queue for a single printer, add the port of that printer as query parameter to the request (`?port=SERIAL_PORT`).

**Response:**

```json
[
  {
    "printJob": { PRINTJOB },
    "origin": "local",
    "gcode": "qig5nteJZerG5yHLSvaKkg7NZT8Ln666oOEsHVDIQcYPTPziM6",
    "port": "tty.usbmodem1411",
    "status": "queued",
    "createdAt": "2015-12-02T12:06:03.069Z",
    "updatedAt": "2015-12-02T12:06:03.069Z",
    "id": 1
  }
]
```

### `POST` /db/queue
**Description:** Add a printJob to the queue of a printer (by serial port).

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| printJob | Int | ID of the printJob to add to the queue. |
| port | String | Name of the port (queue) to add the printJob to (without the `/dev/` part). |

**Response:**

``` json
{
  "message": "Printjob added to queue",
  "queueItem": {
    "origin": "local",
    "gcode": "qig5nteJZerG5yHLSvaKkg7NZT8Ln666oOEsHVDIQcYPTPziM6",
    "printJob": { PRINTJOB },
    "port": "tty.usbmodem1411",
    "status": "queued",
    "createdAt": "2015-12-02T12:06:03.069Z",
    "updatedAt": "2015-12-02T12:06:03.069Z",
    "id": 1
  }
}
```

### `DELETE` /db/queue/:id
**Description:** Remove item from the queue

**Response:**

``` json
{
   "message": "Queueitem deleted"
}
```