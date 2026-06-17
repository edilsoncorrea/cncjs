---
inclusion: auto
---

# Extension Points & Integration

## How to Extend CNCjs

CNCjs was designed with several integration mechanisms. Understanding these is key for building an ecosystem around it.

## 1. Pendants (External Clients)

Pendants are external applications that connect to CNCjs via Socket.IO to provide alternative UIs (mobile, physical buttons, etc.).

### Using `cncjs-controller` npm package

```javascript
import { Controller } from 'cncjs-controller';

const controller = new Controller();

// Connect to CNCjs server
controller.connect('http://localhost:8000', {
  token: 'YOUR_JWT_TOKEN'
});

// Open a serial port
controller.openPort('/dev/ttyUSB0', {
  controllerType: 'Grbl',
  baudrate: 115200
});

// Send G-code
controller.write('/dev/ttyUSB0', 'G0 X10 Y10\n');

// Listen for events
controller.on('serialport:read', (data) => {
  console.log('Machine says:', data);
});
```

### Authentication for Pendants

1. Obtain a JWT token via `POST /api/signin`
2. Pass token in Socket.IO handshake: `{ query: { token } }`
3. Token lifetime configured via `accessTokenLifetime` in `.cncrc`

## 2. Custom Widgets (Iframe)

The Custom widget embeds external web content via iframe.

### CLI Mount Point
```bash
cncjs -m /widget:https://my-widget-url.com/v1/
```

### Communication API
- Parent ↔ iframe via `window.postMessage`
- Widget receives machine state, can send commands
- See `cncjs-widget-boilerplate` for starter template

## 3. System Events & Commands

### Event Triggers
Events fire at system/machine lifecycle points:
- `startup` — server started
- `port:open` — serial port opened
- `port:close` — serial port closed
- `gcode:pause` — G-code execution paused (M0/M1/M6)

### Commands API
Shell commands configurable via UI or API (`/api/commands`):
- Triggered manually or via events
- Run with `taskRunner.run(command)`
- Status emitted via `task:start`, `task:finish`, `task:error`

## 4. Macros

G-code macros with expression evaluation:

```gcode
; Variables available:
; posx, posy, posz — work position
; mposx, mposy, mposz — machine position
; xmin, xmax, ymin, ymax, zmin, zmax — bounding box

%_z=posz          ; store current Z
G91               ; relative mode
G0 Z5             ; raise Z
G90               ; absolute mode
G0 X0 Y0          ; go to origin
G0 Z[_z]          ; return to stored Z
```

### Built-in Commands
- `%msg "text"` — display message during pause
- `%wait [seconds]` — pause execution (default 0.5s)
- `%var=expression` — evaluate and store variable

## 5. Watch Directory

CNCjs monitors a configurable directory for G-code files:
- Files appear in the Watch widget
- Users can load them directly from the UI
- Useful for CAM software output directories

## 6. Tool Change Policies

Configurable M6 handling:
| Policy | Behavior |
|--------|----------|
| 0 - Ignore | Comments out M6, pauses for acknowledgment |
| 1 - Send | Passes M6 to firmware as-is |
| 2 - Manual WCS | Pauses, probes new tool using WCS offset |
| 3 - Manual TLO | Pauses, probes new tool using TLO |
| 4 - Custom Probing | Pauses, runs custom probe sequence |

## 7. Autolevel (PCB Probing)

Surface probing and G-code compensation:
1. Define probe grid (X/Y bounds, spacing)
2. CNCjs generates probe commands (G38.2)
3. Collects Z heights at grid points
4. Applies bilinear interpolation to compensate Z during cuts
5. Events: `autolevel:update`, `autolevel:complete`

## 8. REST API for Automation

All CRUD resources available via REST for scripting:
- Manage macros, machines, users programmatically
- Upload G-code files
- Monitor active controllers
- Trigger commands

## Integration Patterns

### Headless Operation
```bash
# Start server without opening browser
cncjs --port 8000
# Connect via API/Socket from your automation
```

### Multi-Client
Multiple browsers/pendants can connect simultaneously. Each joins the port's Socket.IO room and receives all events.

### Remote Access
Set `allowRemoteAccess: true` in `.cncrc` + configure IP whitelist for network access.
