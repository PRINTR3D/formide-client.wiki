## Events
You can listen to real time events from the client through a websocket connection.

You can connect to the websocket events with a socket.io client. Here's an example how to connect using socket.io for browser:

```
var socket = io("http://YOUR_FORMIDE_CLIENT_IP:1337");

// Emit authentication. You need an API access token and the type is 'user'
socket.emit('authenticate', {
    accessToken: "YOUR_ACCESS_TOKEN",
    type: "user"
}, function(err, success) {
    console.log(success);
});
```

As you can see, after connecting to the API with socket.io, you need to emit an authentication event to let our server know who the user is for this socket session. This access token can be obtained via the `/auth/login` HTTP endpoint. If the callback returns a successful response, the relevant events will come in.

---
## Printer
You can listen to real time events from any connected printer. This includes connecting/disconnecting printers, status updates, print progress and notifications from your active prints.

### Connected
Triggered when new printer was found on serial connection.

```
socket.on('printer.connected', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME"
    } */
});
```

### Online
Triggered when connecting to printer was successful and baudrate was detected.

```
socket.on('online', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME"
    } */
});
```

### Disconnected
Triggered when serial connection to printer is terminated.

```
socket.on('printer.disconnected', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME"
    } */
});
```

### Status

```
socket.on('printer.status', function(status) {
    // do something with status
    // status looks like this:
    
    /* {
        device: "DEVICE_ID",
    } */
});
```

### Started

```
socket.on('printer.started', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME",
        printjobID: ID_OF_CURRENT_PRINTJOB
    } */
});
```

### Paused

```
socket.on('printer.paused', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME",
        printjobID: ID_OF_CURRENT_PRINTJOB
    } */
});
```

### Resumed

```
socket.on('printer.resumed', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME",
        printjobID: ID_OF_CURRENT_PRINTJOB
    } */
});
```

### Stopped

```
socket.on('printer.stopped', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME",
        printjobID: ID_OF_CURRENT_PRINTJOB
    } */
});
```

### Finished

```
socket.on('printer.finished', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        device: "DEVICE_ID",
        port: "SERIAL_PORT_NAME",
        printjobID: ID_OF_CURRENT_PRINTJOB,
        stats: {
            totalTime: "TOTAL_PRINTING_TIME_IN_SECONDS"	
        }
    } */
});
```

### Setup
To setup a new printer, you can listen to `printer.connected` and check if the port that's in the data object is already configured or not. This is already taken care of by the default interface that ships with the client.

---
## Slicer
The slicer module outputs events when you started slicing, when a slice is finished or when an error occurred. You can for example notify a user that slicing finished by using these events.

### Started
When the slicer started slicing, you get an event with data about the slice job.

```
socket.on('slicer.started', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        
    } */
});
```

### Finished
When the slicer finished slicing, you get an event with data about the finished slice job.

```
socket.on('slicer.finished', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        
    } */
});
```

### Failed
When an error occured during slicing, you'll receive an failed event with information about the error.

```
socket.on('slicer.failed', function(data) {
    // do something with data
    // data looks like this:
    
    /* {
        
    } */
});
```