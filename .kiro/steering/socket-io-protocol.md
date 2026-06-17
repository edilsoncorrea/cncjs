---
inclusion: manual
---

# Socket.IO Protocol Reference

## Connection

### Establishing Connection

```javascript
import io from 'socket.io-client';

const socket = io('http://localhost:8000', {
  query: { token: 'JWT_TOKEN_HERE' }
});
```

### Authentication Middleware (server-side)

1. `socketio-jwt` validates token in handshake
2. IP address checked against whitelist (`range_check`)
3. User validated against stored users
4. On success, `socket.decoded_token` contains user object

### On Connect

Server emits `startup` with:
```json
{
  "loadedControllers": ["Grbl", "Marlin", "Smoothie", "TinyG"],
  "baudrates": [9600, 19200, 38400, 57600, 115200, 250000],
  "ports": [{"path": "/tmp/ttyGRBL", "manufacturer": "Grbl Simulator"}]
}
```

## Port Management

### List Available Ports

```javascript
// Client
socket.emit('list');

// Server responds with
socket.on('serialport:list', (ports) => {
  // ports = [{port: "/dev/ttyUSB0", manufacturer: "Arduino", inuse: false}, ...]
});
```

### Open Port

```javascript
socket.emit('open', '/dev/ttyUSB0', {
  controllerType: 'Grbl',  // 'Grbl' | 'Marlin' | 'Smoothie' | 'TinyG'
  baudrate: 115200,
  rtscts: false,
  pin: undefined
}, (err) => {
  if (err) console.error('Failed to open:', err);
  else console.log('Port opened');
});
```

### Close Port

```javascript
socket.emit('close', '/dev/ttyUSB0', (err) => {
  if (err) console.error('Failed to close:', err);
});
```

## Command Execution

### Generic Command

```javascript
// Send a controller command
socket.emit('command', '/dev/ttyUSB0', 'gcode', 'G0 X10 Y20');
socket.emit('command', '/dev/ttyUSB0', 'homing');
socket.emit('command', '/dev/ttyUSB0', 'unlock');
socket.emit('command', '/dev/ttyUSB0', 'feedhold');
socket.emit('command', '/dev/ttyUSB0', 'cyclestart');
socket.emit('command', '/dev/ttyUSB0', 'gcode:pause');
socket.emit('command', '/dev/ttyUSB0', 'gcode:resume');
socket.emit('command', '/dev/ttyUSB0', 'gcode:stop');
```

### Raw Write

```javascript
// Write data directly to serial port
socket.emit('write', '/dev/ttyUSB0', 'G0 X10\n', { source: 'client' });

// Write with newline appended
socket.emit('writeln', '/dev/ttyUSB0', 'G0 X10', { source: 'client' });
```

## Server → Client Events

### Serial Data

```javascript
// Raw data from machine
socket.on('serialport:read', (data) => {
  // data = "ok" | "error:2" | "<Idle|MPos:0.000,0.000,0.000|...>" | etc.
});

// Echo of data sent to machine
socket.on('serialport:write', (data, context) => {
  // context = { source: 'client' | 'feeder' | 'sender' }
});
```

### Workflow State

```javascript
socket.on('workflow:state', (state) => {
  // state = 'idle' | 'running' | 'paused'
});
```

### Controller State & Settings

```javascript
// Grbl-specific
socket.on('Grbl:state', (state) => {
  // { status: { activeState, mpos, wpos, ... }, parserstate: {...} }
});

socket.on('Grbl:settings', (settings) => {
  // { version, parameters, settings: { $0: '10', $1: '25', ... } }
});
```

### G-code Sender Progress

```javascript
socket.on('sender:status', (status) => {
  // { sp: 0, hold: false, holdReason: null,
  //   name: 'file.gcode', size: 1024,
  //   total: 100, sent: 50, received: 48,
  //   startTime: ..., finishTime: ..., elapsedTime: ..., remainingTime: ... }
});
```

### Autolevel Events

```javascript
socket.on('autolevel:update', (data) => {
  // { current: 5, total: 25, probedPos: {x, y, z}, minZ, maxZ, maxDeviation }
});

socket.on('autolevel:complete', () => {
  // Probing grid finished
});
```

### Task Events

```javascript
socket.on('task:start', (taskId) => {});
socket.on('task:finish', (taskId, code) => {});
socket.on('task:error', (taskId, err) => {});
```

### Config Change

```javascript
socket.on('config:change', (config) => {
  // .cncrc file was modified
});
```

## Room-Based Communication

When a port is opened, the socket joins a room named after the port path.
All events related to that port are broadcast to the room, so multiple clients see the same data.

```
socket.join('/dev/ttyUSB0')  // done automatically on 'open'
socket.leave('/dev/ttyUSB0') // done automatically on 'close'
```

## Disconnect Handling

On client disconnect:
1. Socket removed from all controllers' connection lists
2. Socket removed from global socket pool
3. If no sockets remain connected to a controller, it stays open (port still active)
4. Controller must be explicitly closed via 'close' event
