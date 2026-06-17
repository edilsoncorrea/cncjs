---
inclusion: manual
---

# G-Code Reference for CNCjs

## Commonly Used G-Codes

### Motion Commands

| Code | Description | Example |
|------|-------------|---------|
| G0 | Rapid move (max speed) | `G0 X10 Y20 Z5` |
| G1 | Linear move (feed rate) | `G1 X10 Y20 F500` |
| G2 | Arc CW (clockwise) | `G2 X10 Y10 I5 J0 F300` |
| G3 | Arc CCW (counter-clockwise) | `G3 X10 Y10 R5 F300` |
| G28 | Return to home position | `G28` or `G28 Z0` |
| G30 | Return to second home | `G30` |
| G38.2 | Probe toward (error if no contact) | `G38.2 Z-10 F50` |
| G38.3 | Probe toward (no error) | `G38.3 Z-10 F50` |
| G38.4 | Probe away (error if no contact) | `G38.4 Z10 F50` |
| G38.5 | Probe away (no error) | `G38.5 Z10 F50` |

### Coordinate System

| Code | Description |
|------|-------------|
| G54-G59 | Work coordinate systems (G54 default) |
| G10 L2 P1 | Set coordinate system offset |
| G10 L20 P1 | Set offset to current position |
| G92 | Set coordinate offset (temporary) |
| G92.1 | Clear G92 offset |

### Distance & Units

| Code | Description |
|------|-------------|
| G20 | Inch units |
| G21 | Millimeter units |
| G90 | Absolute distance mode |
| G91 | Incremental distance mode |
| G53 | Move in machine coordinates (one-shot) |

### Feed & Speed

| Code | Description |
|------|-------------|
| G93 | Inverse time feed mode |
| G94 | Units per minute feed mode (default) |
| F | Feed rate | 
| S | Spindle speed (RPM) |

### Plane Selection

| Code | Description |
|------|-------------|
| G17 | XY plane (default) |
| G18 | XZ plane |
| G19 | YZ plane |

### Canned Cycles

| Code | Description |
|------|-------------|
| G80 | Cancel canned cycle |
| G43.1 | Dynamic tool length offset |
| G49 | Cancel tool length offset |

## M-Codes

| Code | Description | CNCjs Handling |
|------|-------------|----------------|
| M0 | Program pause | Pauses workflow, shows message |
| M1 | Optional stop | Pauses workflow |
| M2 | Program end | Stops sender |
| M3 | Spindle CW | Sent to firmware |
| M4 | Spindle CCW | Sent to firmware |
| M5 | Spindle stop | Sent to firmware |
| M6 | Tool change | Configurable policy (see below) |
| M7 | Mist coolant ON | Sent to firmware |
| M8 | Flood coolant ON | Sent to firmware |
| M9 | Coolant OFF | Sent to firmware |
| M30 | Program end + rewind | Stops sender |

## CNCjs Expression System

In macros, expressions in `[brackets]` are evaluated:

### Available Variables

| Variable | Description |
|----------|-------------|
| `posx`, `posy`, `posz` | Work position |
| `mposx`, `mposy`, `mposz` | Machine position |
| `xmin`, `xmax` | X bounds of loaded G-code |
| `ymin`, `ymax` | Y bounds of loaded G-code |
| `zmin`, `zmax` | Z bounds of loaded G-code |

### Custom Variables

```gcode
%_myvar=posx+10     ; assign
G0 X[_myvar]        ; use
```

### Built-in Commands

```gcode
%msg "Pausing for tool change"   ; show message
%wait 2.0                         ; wait 2 seconds (sends G4 P2.000)
```

## Tool Change (M6) Policies in CNCjs

| Policy | Value | Behavior |
|--------|-------|----------|
| Ignore M6 | 0 | Comments out M6, pauses for user |
| Send M6 | 1 | Passes M6 directly to firmware |
| Manual WCS | 2 | Pauses, user changes tool, probes with WCS offset |
| Manual TLO | 3 | Pauses, user changes tool, probes with tool length offset |
| Custom Probing | 4 | Pauses, runs custom probe macro |

## Jogging (Grbl $J)

```
$J=G91 X10 F1000    ; jog +10mm X at 1000mm/min
$J=G91 Y-5 F500     ; jog -5mm Y
$J=G91 Z1 F200      ; jog +1mm Z
```

Jog is cancellable in real-time (0x85 command). CNCjs uses jog for the Axes widget buttons.

## Feed Rate Override (Grbl v1.1)

Real-time override commands (single byte, no buffer):
- `0x90` — Reset to 100%
- `0x91` — +10%
- `0x92` — -10%
- `0x93` — +1%
- `0x94` — -1%
- `0x95` — Reset rapid to 100%
- `0x96` — Rapid 50%
- `0x97` — Rapid 25%

Spindle override:
- `0x99` — Reset to 100%
- `0x9A` — +10%
- `0x9B` — -10%
- `0x9C` — +1%
- `0x9D` — -1%
- `0x9E` — Toggle spindle stop
