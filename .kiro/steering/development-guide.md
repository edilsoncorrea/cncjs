---
inclusion: auto
---

# Development Guide

## Commands

```bash
yarn dev              # Dev server (Webpack HMR + Express on port 8000)
yarn win-dev          # Windows dev (PowerShell build script variant)
yarn build            # Production build (output in dist/)
yarn lint             # ESLint + Stylint + i18n JSON validation
yarn eslint           # ESLint only
yarn test             # Jest tests (Node env, 10s timeout)
```

## Dev Server Setup

`yarn dev` runs concurrently:
1. **Webpack Dev Server** — serves frontend with HMR at webpack port
2. **CNCjs Server** — Express backend at port 8000

The backend proxies to webpack dev server for frontend assets.

## Testing

### Jest Configuration
- Test environment: Node
- Test files: `src/server/**/__tests__/**/*.test.js` and `grbl-simulator/__tests__/**/*.test.js`
- Coverage: `src/server/**/*.js`
- Timeout: 10s
- Setup: `jest-setup.js`
- Transform: Babel with `@babel/preset-env` targeting current Node

### Grbl Simulator
Located in `grbl-simulator/`:
- `grbl-simulator.js` — Full Grbl v1.1 state machine (states, settings, motion, positions)
- `grbl-server.js` — TCP server wrapping the simulator
- `serial-bridge.js` — Creates virtual serial port connected to simulator
- `test-client/` — Manual test scripts for interactive testing
- `__tests__/` — Jest integration tests

Usage in tests:
```javascript
const { GrblSimulator } = require('../grbl-simulator/grbl-simulator');
const sim = new GrblSimulator();
sim.processLine('G0 X10 Y20');
// sim.getStatusReport() → '<Idle|MPos:10.000,20.000,0.000|...>'
```

## Code Conventions

### JavaScript Only
- No TypeScript anywhere in the project
- ES modules with Babel transpilation
- Class components (React 15.6 — no hooks, no functional components with state)

### Style
- ESLint config extends `trendmicro`
- Stylus for all CSS (`.styl` files)
- No CSS modules, no Sass, no CSS-in-JS (except minimal styled-components usage)
- Bootstrap 3 grid system

### Naming
- Controller files: `{Firmware}Controller.js`, `{Firmware}Runner.js`, `{Firmware}LineParser*.js`
- API files: `api.{resource}.js`
- Widget directories: PascalCase matching feature name

### Imports
- Webpack alias: `@app` → `src/app`
- Lodash: individual function imports (`import _get from 'lodash/get'`)
- Server uses ES module syntax (transpiled by Babel)

## Adding a New API Endpoint

1. Create `src/server/api/api.{resource}.js` with handler functions
2. Export from `src/server/api/index.js`
3. Register routes in `src/server/app.js` under authorized access section
4. Follow existing CRUD pattern: `fetch`, `create`, `read`, `update`, `__delete`

## Adding a New Widget

1. Create directory `src/app/widgets/{WidgetName}/`
2. Implement main component (class-based)
3. Register in workspace layout configuration
4. Use `WidgetConfig` for persistent per-widget settings
5. Connect to Redux store or Socket.IO events as needed

## Adding a New Controller (Firmware)

1. Create `src/server/controllers/{Firmware}/` directory
2. Implement:
   - `constants.js` — firmware identifier, states, errors
   - `{Firmware}Runner.js` — state machine with LineParser
   - `{Firmware}LineParser.js` — response dispatcher
   - `{Firmware}LineParserResult*.js` — individual response parsers
   - `{Firmware}Controller.js` — main class (extends pattern from GrblController)
3. Export from `src/server/controllers/index.js`
4. Register in `CNCEngine.js` (`isValidController` + `controllerClass`)
5. Add widget in `src/app/widgets/{Firmware}/`

## Build System

### Webpack 5
- `webpack.config.development.js` — dev with HMR, source maps
- `webpack.config.production.js` — optimized build
- Loaders: babel-loader, stylus-loader, file-loader, url-loader
- Plugins: HtmlWebpackPlugin, MiniCssExtractPlugin, ESLintWebpackPlugin

### Babel 7
- Presets: `@babel/preset-env`, `@babel/preset-react`
- Plugins: `@babel/plugin-transform-runtime`, `babel-plugin-lodash`
- `babel.config.js` at project root

### Output
Production build outputs to `dist/cncjs/`:
- Server files (transpiled)
- Frontend bundle (minified)
- Static assets
- Electron entry point

## Electron Desktop App

- `src/electron-app/` contains main process code
- `electron-builder` packages for macOS/Windows/Linux
- Auto-updater support via `AutoUpdater.js`
- Platform-specific menu templates
