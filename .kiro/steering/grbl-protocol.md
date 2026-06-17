---
inclusion: manual
---

# Grbl Protocol Reference

## Overview

Grbl is the most common firmware for hobby CNC machines. It runs on Arduino (ATmega328p) and communicates via serial (USB). CNCjs implements the full Grbl v1.1 protocol.

## States

| State | Description |
|-------|-------------|
| Idle | Machine is idle, ready for commands |
| Run | Executing G-code motion |
| Hold | Feed hold active (paused mid-motion) |
| Door | Safety door open |
| Home | Homing cycle in progress |
| Alarm | Error condition, requires unlock ($X) or reset |
| Check | Check mode (parses G-code without motion) |
| Sleep | Sleep mode ($SLP) |

## Real-Time Commands (no buffer consumption)

| Char | Command | Effect |
|------|---------|--------|
| `?` | Status Report | Returns `<State\|MPos:...\|...>` |
| `!` | Feed Hold | Pauses motion (deceleration) |
| `~` | Cycle Start | Resumes after hold |
| `0x18` | Soft Reset (Ctrl-X) | Resets Grbl |
| `0x84` | Safety Door | Triggers door state |
| `0x85` | Jog Cancel | Cancels active jog |

## System Commands

| Command | Response |
|---------|----------|
| `$$` | All settings ($0-$132) |
| `$#` | G-code parameters (G54-G59, G28, G30, PRB, TLO) |
| `$G` | Parser state (modal groups) |
| `$I` | Build info |
| `$N` | Startup blocks |
| `$H` | Run homing cycle |
| `$X` | Kill alarm lock |
| `$SLP` | Enter sleep mode |
| `$J=...` | Jog command |
| `$C` | Toggle check mode |

## Status Report Format (v1.1)

```
<State|MPos:x,y,z|FS:feed,speed|Bf:blocks,bytes|Ov:x,y,z|Pn:pins|WCO:x,y,z>
```

- `MPos` / `WPos` — machine or work position
- `FS` — feed rate and spindle speed
- `Bf` — planner buffer and serial RX buffer
- `Ov` — feed/rapid/spindle override percentages
- `Pn` — input pin states (X, Y, Z, P, D, H, R, S)
- `WCO` — work coordinate offset (sent periodically)

## Streaming Protocol

CNCjs uses **character-counting** streaming:
1. Track bytes sent vs acknowledged (buffer size = 128 - 8 = 120 bytes)
2. Send lines until buffer would overflow
3. On `ok` or `error`, deduct line length from count
4. Continue sending next line

This maximizes throughput vs simple send-wait protocol.

## Key Settings

| Setting | Description | Default |
|---------|-------------|---------|
| $0 | Step pulse (µs) | 10 |
| $1 | Step idle delay (ms) | 25 |
| $10 | Status report mask | 1 |
| $13 | Report inches | 0 (mm) |
| $20 | Soft limits | 0 (off) |
| $21 | Hard limits | 0 (off) |
| $22 | Homing enable | 0 (off) |
| $30 | Max spindle RPM | 1000 |
| $32 | Laser mode | 0 (off) |
| $100-$102 | Steps/mm (X,Y,Z) | 250 |
| $110-$112 | Max rate mm/min | 500 |
| $120-$122 | Acceleration mm/s² | 10 |
| $130-$132 | Max travel mm | 200 |

## Error Codes

Errors return `error:N` where N is:
- 1: Expected command letter
- 2: Bad number format
- 8: Not idle (can't change settings while running)
- 9: G-code lock (alarm/jog state)
- 11: Line overflow (>80 chars)
- 15: Travel exceeded (jog)
- 22: Undefined feed rate

## Alarm Codes

Alarms return `ALARM:N`:
- 1: Hard limit triggered
- 2: Soft limit exceeded
- 3: Abort during cycle
- 4-5: Probe failure
- 6-9: Homing failure

## CNCjs Implementation

The Grbl controller in CNCjs (`src/server/controllers/Grbl/`):
- `GrblController.js` — main controller class
- `GrblRunner.js` — state machine tracking settings, position, modes
- `GrblLineParser.js` — dispatches lines to specific parsers
- `GrblLineParserResult*.js` — individual response parsers (status, ok, error, alarm, settings, parameters, etc.)
