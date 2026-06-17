---
inclusion: auto
---

# CNCjs — Project Overview

## What is CNCjs

CNCjs is a web-based CNC controller interface. It connects to CNC machines (routers, mills, laser cutters, 3D printers with CNC capabilities) via serial port and provides a browser UI for controlling them in real time.

## Architecture

```
Browser (React) ←→ Socket.IO ←→ Express Server ←→ Serial Port ←→ CNC Machine
```

- **Frontend**: React 15.6 SPA with modular widgets
- **Backend**: Node.js/Express server that manages serial connections
- **Communication**: Socket.IO for real-time bidirectional events
- **Hardware**: node-serialport for USB/serial connection to firmware

## Supported Firmwares

| Firmware | Typical Hardware | Protocol |
|----------|-----------------|----------|
| Grbl v0.9/v1.1 | Arduino-based CNC (most common) | Serial line-based |
| Marlin | 3D printers, some CNC | Serial G-code |
| Smoothieware | ARM boards (Smoothieboard) | Serial G-code |
| TinyG / g2core | Synthetos boards | JSON-wrapped serial |

## Key Directories

- `src/app/` — React frontend (widgets, containers, Redux store, Stylus styles)
- `src/server/` — Express backend (controllers, services, API, i18n)
- `src/server/controllers/` — Firmware-specific protocol implementations
- `src/server/services/` — Core services (CNCEngine, configstore, monitor, taskrunner)
- `src/server/api/` — REST API endpoints
- `src/electron-app/` — Electron desktop wrapper
- `grbl-simulator/` — TCP-based Grbl simulator for testing
- `src/lib/` — Shared utilities (3D visualization, G-code tools)

## Technology Stack

| Layer | Tech |
|-------|------|
| Language | JavaScript only (no TypeScript) |
| Frontend | React 15.6, Redux, React Router 4, Three.js, Stylus |
| Backend | Node.js ≥18, Express 4, Socket.IO 2 |
| Serial | node-serialport 10 |
| Auth | JWT (jsonwebtoken, express-jwt, socketio-jwt) |
| Build | Webpack 5, Babel 7, Yarn 3 |
| Desktop | Electron 22 |
| Tests | Jest 30 |
| i18n | i18next (17 languages) |

## Configuration

The app uses `~/.cncrc` (JSON) for persistent settings:
- `watchDirectory` — folder to watch for G-code files
- `accessTokenLifetime` — JWT token expiry (default "30d")
- `allowRemoteAccess` — allow non-localhost connections
- `ports` — custom serial port definitions
- `baudrates` — custom baud rate options

The configstore service (`src/server/services/configstore/`) manages runtime configuration with file-watching for live reloads.
