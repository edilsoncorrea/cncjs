---
inclusion: auto
---

# Backend Architecture

## Server Startup Flow

1. `bin/cncjs` → CLI entry point (commander)
2. `src/server-cli.js` → parses args, starts HTTP server
3. `src/server/app.js` → configures Express middleware, routes, auth
4. `src/server/services/cncengine/` → starts Socket.IO server on top of HTTP

## Core Services (`src/server/services/`)

### CNCEngine (`cncengine/`)
The heart of the system. A Socket.IO server that:
- Authenticates WebSocket connections via JWT
- Lists available serial ports
- Opens/closes serial connections
- Routes G-code commands to the active controller
- Broadcasts events to all connected clients
- Manages "rooms" — each open port is a Socket.IO room

### ConfigStore (`configstore/`)
File-based JSON configuration with:
- Live reload via `fs.watchFile`
- EventEmitter for change notifications
- Lodash get/set/unset for nested paths
- Default state includes `controller.exception.ignoreErrors`

### Monitor (`monitor/`)
Watches a directory for new G-code files (configured via `watchDirectory`).

### TaskRunner (`taskrunner/`)
Executes shell commands triggered by system events (startup, port:open, port:close).

## Controller Architecture (`src/server/controllers/`)

Each firmware has its own controller class following this pattern:

```
Controller (e.g., GrblController)
├── SerialConnection — manages the physical port
├── Runner (e.g., GrblRunner) — parses firmware responses via LineParser
├── Feeder — feeds manual/MDI commands one at a time
├── Sender — streams G-code files with flow control (char-counting)
├── Workflow — state machine (Idle, Running, Paused)
├── EventTrigger — fires system/gcode triggers
└── MessageSlot — holds %msg values for pause display
```

### Controller Lifecycle
1. `new Controller(engine, {port, baudrate, rtscts, pin})`
2. `controller.addConnection(socket)` — attach a client
3. `controller.open(callback)` — open serial port
4. Commands flow: `socket.on('command')` → `controller.command(cmd, ...args)`
5. Data flow: `serial data` → `runner.parse()` → events → `socket.emit()`
6. `controller.close(callback)` — close port and cleanup

### Available Controller Commands
- `gcode` — send raw G-code
- `gcode:pause` / `gcode:resume` / `gcode:stop` — workflow control
- `feedhold` / `cyclestart` / `homing` / `unlock` — firmware actions
- `tool:change` — manual tool change sequence
- Firmware-specific realtime commands

## REST API (`src/server/api/`)

All endpoints are prefixed with the configured route (default `/`) + `api/`.
Auth: JWT required (except `POST /api/signin`). In dev mode, auth is bypassed.

| Resource | CRUD | Notes |
|----------|------|-------|
| `/api/signin` | POST | Public. Returns JWT token |
| `/api/version/latest` | GET | Checks npm for updates |
| `/api/state` | GET/POST/DELETE | App-level key-value state |
| `/api/gcode` | GET/POST | Upload/fetch loaded G-code |
| `/api/gcode/download` | GET/POST | Download G-code file |
| `/api/controllers` | GET | Active controller connections |
| `/api/commands` | CRUD + run | Shell commands (events) |
| `/api/events` | CRUD | System event triggers |
| `/api/machines` | CRUD | Machine profiles |
| `/api/macros` | CRUD | G-code macros |
| `/api/mdi` | CRUD + bulkUpdate | Manual Data Input entries |
| `/api/users` | CRUD | User management |
| `/api/watch/files` | GET/POST | Watch directory listing |
| `/api/watch/file` | GET/POST | Read a watched file |
| `/api/tool` | GET/POST | Tool change configuration |

## Socket.IO Events

### Client → Server
| Event | Args | Description |
|-------|------|-------------|
| `list` | — | Request serial port list |
| `open` | port, options, callback | Open serial connection |
| `close` | port, callback | Close serial connection |
| `command` | port, cmd, ...args | Execute controller command |
| `write` | port, data, context | Write raw data to port |
| `writeln` | port, data, context | Write data + newline |

### Server → Client
| Event | Data | Description |
|-------|------|-------------|
| `startup` | {loadedControllers, baudrates, ports} | On connection |
| `serialport:list` | [{port, manufacturer, inuse}] | Port listing |
| `serialport:read` | string | Data from machine |
| `serialport:write` | data, context | Echo of sent data |
| `workflow:state` | state | Idle/Running/Paused |
| `task:start/finish/error` | ... | Shell task lifecycle |
| `config:change` | config | Config file changed |
| `autolevel:update` | {current, total, ...} | Probe progress |
| `autolevel:complete` | — | Probing done |

## Authentication Flow

1. Client POSTs to `/api/signin` with credentials
2. Server returns JWT signed with `settings.secret`
3. Client connects Socket.IO with token in handshake query
4. `socketio-jwt` middleware validates token
5. IP address access control checked via `range_check`
6. User validated against stored users
