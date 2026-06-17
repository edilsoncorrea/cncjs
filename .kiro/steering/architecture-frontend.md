---
inclusion: auto
---

# Frontend Architecture

## Entry Point

`src/app/index.jsx` — mounts the React app with Redux store, Router, and i18n.

## Directory Structure

```
src/app/
├── api/          — HTTP client (superagent) for REST endpoints
├── assets/       — static files bundled by Webpack
├── components/   — shared React components
├── config/       — app configuration
├── constants/    — action types, enums
├── containers/   — page-level components (App, Workspace, Settings)
├── fonts/        — icon fonts
├── i18n/         — translation JSON files (17 languages)
├── images/       — UI images
├── lib/          — utilities (3D viz, G-code parsing, controller client)
├── store/        — Redux store setup
├── styles/       — global Stylus files
├── widgets/      — modular UI panels (the core of the UI)
└── index.jsx     — app entry
```

## Widget System

Widgets are the main UI building blocks. Each widget is a self-contained panel:

| Widget | Purpose |
|--------|---------|
| **Connection** | Serial port selection, connect/disconnect |
| **Axes** | DRO (Digital Readout), jogging buttons, go-to-zero |
| **Console** | Raw G-code terminal with history |
| **Visualizer** | 3D toolpath rendering (Three.js) |
| **GCode** | File upload, stats, line-by-line view |
| **Probe** | Z-probe, XYZ probe workflows |
| **Autolevel** | PCB auto-leveling (surface probing + compensation) |
| **Laser** | Laser-specific controls (power, test fire) |
| **Spindle** | Spindle RPM control |
| **Macro** | Custom G-code sequences with variables |
| **Webcam** | Embedded camera feed |
| **Tool** | Tool change management |
| **Custom** | Iframe widget for external plugins |
| **Grbl/Marlin/Smoothie/TinyG** | Firmware-specific status panels |

Each widget has:
- `index.js` — main component
- `WidgetConfig.js` — per-widget localStorage settings
- Associated Stylus files for styling

## State Management

- **Redux** for global app state
- **React class components** (React 15.6 — no hooks)
- **react-router-redux** for route sync
- **PubSub** (`pubsub-js`) for cross-widget communication
- **Socket.IO client** for real-time machine state

## Communication with Backend

### Socket.IO (real-time)
- Connection widget establishes Socket.IO connection with JWT
- All machine communication flows through Socket.IO events
- Widget components subscribe to events for live updates

### REST API (configuration)
- `superagent` HTTP client (`src/app/api/`)
- Used for CRUD operations (macros, users, machines, etc.)
- JWT token attached to all requests

## 3D Visualizer

Uses Three.js 0.103 to render:
- G-code toolpath (parsed from uploaded files)
- Machine coordinate grid
- Tool position indicator
- Work envelope boundaries

Key libs: `gcode-parser`, `gcode-interpreter`, `gcode-toolpath`

## Styling

- **Stylus** preprocessor (`.styl` files)
- **Bootstrap 3.3** for grid/base components
- **Font Awesome 4.7** for icons
- **normalize.css** for cross-browser reset
- **perfect-scrollbar** for custom scrollbars
- Webpack alias: `@app` → `src/app`

## Internationalization

- `i18next` + `react-i18next` (HOC-based, not hooks)
- `i18next-browser-languagedetector` for auto-detection
- `i18next-http-backend` loads translations from server
- 17 language packs in `src/app/i18n/`
- All user-facing strings must go through `t()` function

## External Plugin System

The **Custom widget** loads external content via iframe:
- URL-based widget mounting (`-m /widget:URL` CLI flag)
- Communicates with parent via `postMessage`
- `cncjs-controller` npm package provides a client API for pendants/widgets

## Keyboard Shortcuts

- `mousetrap` library for keyboard binding
- Jog shortcuts, workflow control, UI navigation
