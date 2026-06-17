---
inclusion: manual
---

# Testing Guide

## Running Tests

```bash
yarn test                  # run all tests
yarn test -- --watch       # watch mode
yarn test -- path/to/file  # run specific test file
```

## Test Configuration

- Framework: Jest 30
- Environment: Node
- Timeout: 10,000ms
- Transform: Babel (`@babel/preset-env` targeting current Node)
- Coverage: `src/server/**/*.js`
- Test match patterns:
  - `src/server/**/__tests__/**/*.test.js`
  - `grbl-simulator/__tests__/**/*.test.js`
- Setup file: `jest-setup.js`

## Test Organization

Tests live in `__tests__/` directories adjacent to the code they test:

```
src/server/controllers/Grbl/
├── GrblController.js
├── GrblRunner.js
├── GrblLineParser.js
└── __tests__/
    └── GrblLineParser.test.js

src/server/lib/
├── Feeder.js
├── Sender.js
└── __tests__/
    ├── Feeder.test.js
    └── Sender.test.js
```

## Grbl Simulator for Testing

The `grbl-simulator/` directory provides a complete Grbl v1.1 simulator:

### Direct Usage in Tests

```javascript
const { GrblSimulator } = require('../../grbl-simulator/grbl-simulator');

describe('Grbl interaction', () => {
  let sim;

  beforeEach(() => {
    sim = new GrblSimulator();
  });

  test('processes G-code', () => {
    const responses = sim.processLine('G0 X10 Y20');
    expect(responses).toContain('ok');
  });

  test('status report', () => {
    const status = sim.processLine('?');
    expect(status[0]).toMatch(/^<.*\|MPos:/);
  });

  test('settings', () => {
    const responses = sim.processLine('$$');
    expect(responses.some(r => r.startsWith('$0='))).toBe(true);
  });
});
```

### TCP Server for Integration Tests

```javascript
const net = require('net');
const { spawn } = require('child_process');

// Start simulator server
const server = spawn('node', ['grbl-simulator/grbl-server.js', '0']);
// Port printed to stdout

// Connect and test
const client = net.connect(port, () => {
  client.write('$$\n');
});
```

### Simulator Features

- Full state machine (Idle, Run, Hold, Alarm, etc.)
- Motion simulation with position interpolation
- 40+ configurable settings ($0-$132)
- G-code parsing (G0/G1/G2/G3, G10/G92, G20/G21, G90/G91)
- Coordinate systems (G54-G59)
- Probe simulation (G38.x)
- Real-time commands (?, !, ~, Ctrl-X)
- Homing cycle simulation
- Jog command support ($J=)

## Writing Tests

### Controller Tests

```javascript
// Test line parser outputs
const GrblLineParserResultStatus = require('../GrblLineParserResultStatus');

test('parses status report', () => {
  const parser = new GrblLineParserResultStatus();
  const result = parser.parse('<Idle|MPos:0.000,1.000,2.000|FS:0,0>');
  
  expect(result.activeState).toBe('Idle');
  expect(result.mpos).toEqual({ x: '0.000', y: '1.000', z: '2.000' });
});
```

### Library Tests

```javascript
const Feeder = require('../Feeder');

test('feeds lines sequentially', () => {
  const feeder = new Feeder();
  const lines = [];
  
  feeder.on('data', (line) => lines.push(line));
  feeder.feed(['G0 X0', 'G0 X10']);
  feeder.next();
  feeder.next();
  
  expect(lines).toEqual(['G0 X0', 'G0 X10']);
});
```

## Coverage

Coverage reports generated in:
- `coverage/lcov-report/` — HTML report
- `coverage/lcov.info` — LCOV format
- Console text summary

Currently covers server-side code only (`src/server/`).
