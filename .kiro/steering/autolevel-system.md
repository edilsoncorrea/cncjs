---
inclusion: manual
---

# Autolevel System (PCB Surface Probing & Compensation)

## Purpose

The Autolevel system was built specifically for **PCB milling** (isolation routing). PCB blanks are rarely perfectly flat — even 0.1mm of surface variation can cause traces to be cut too deep (shorts) or not cut at all (open circuits). Autolevel probes the copper surface at a grid of points, builds a height map, and adjusts all Z values in the G-code to follow the actual surface contour.

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend: Autolevel Widget (src/app/widgets/Autolevel/)     │
│  Wizard: Landing → Setup Probe → Probing → Apply            │
│  3D Visualizer integration via PubSub                        │
└─────────────────────────┬───────────────────────────────────┘
                          │ Socket.IO commands
┌─────────────────────────┴───────────────────────────────────┐
│  Backend: Controller commands (autolevel:*)                   │
│  + autolevel library (src/server/lib/autolevel.js)           │
│  Probe data tracked in controller.probeState                 │
└─────────────────────────┬───────────────────────────────────┘
                          │ G38.2 probe commands via serial
┌─────────────────────────┴───────────────────────────────────┐
│  CNC Machine: Z-probe (touch plate / probe pin)              │
└─────────────────────────────────────────────────────────────┘
```

## User Workflow (Widget Views)

### 1. Landing View (`VIEW_LANDING`)
- Start new probe session
- Load existing `.probe` file
- Shows instructions

### 2. Setup Probe View (`VIEW_SETUP_PROBE`)
Configure the probe grid:
- **Start X/Y**: Lower-left corner of probe area
- **End X/Y**: Upper-right corner of probe area
- **Step X/Y**: Grid spacing (default 10mm)
- **Clearance Z**: Safe travel height (default 5mm)
- **Start Z**: Height to begin probing from (default 5mm)
- **End Z**: Maximum probe depth (default -5mm)
- **Feed Rate**: Probe speed (default 25mm/min)

The 3D visualizer shows an interactive overlay that the user can drag/resize.

### 3. Probing View (`VIEW_PROBING`)
- Shows real-time progress (point N of M)
- Displays min/max Z and deviation stats
- Probe points appear in visualizer as they're collected
- Can stop probing mid-run

### 4. Apply View (`VIEW_APPLY`)
- Shows complete height map statistics
- **Apply to G-code**: compensates loaded file and reloads it
- **Export levelled G-code**: downloads compensated file
- **Save probe data**: exports `.probe` file for reuse

## Controller Commands

| Command | Args | Description |
|---------|------|-------------|
| `autolevel:start` | `{mode:'full', startX, endX, stepX, startY, endY, stepY, clearanceZ, startZ, endZ, feedrate}` | Start full grid probe |
| `autolevel:start` | `{mode:'test', clearanceZ, startZ, endZ, feedrate}` | Single test probe at current XY |
| `autolevel:stop` | — | Reset machine, clear probe state |
| `autolevel:getProbeState` | callback | Get current probe state (for reconnection) |
| `autolevel:applyProbeCompensation` | `{gcode, probeData}`, callback | Apply Z compensation to G-code string |
| `autolevel:loadFromFile` | filepath, callback | Load probe data from file |
| `autolevel:saveToFile` | filepath, callback | Save probe data to file |

## Probe G-code Generation (Server Side)

For each grid point, the controller generates:

```gcode
(Auto Level: probing point N)
G90                      ; absolute mode
G0 Z{clearanceZ}        ; safe height
G0 X{x} Y{y}           ; move to probe point
G0 Z{startZ}           ; descend to start height
G38.2 Z{endZ} F{rate}  ; probe downward (first point uses half feed rate)
G0 Z{clearanceZ}        ; retract to safe height
```

The first probe point uses `feedrate / 2` for extra safety on initial contact.

## Probe Data Collection

When the firmware reports `[PRB:x,y,z:1]` (probe success):

1. Controller extracts machine-coordinate position
2. Converts to work coordinates: `probedPos = PRB - WCO`
3. If `$13=1` (inches), converts to mm: `probedPos = in2mm(probedPos)`
4. Appends to `probeState.probedPositions[]`
5. Updates `minZ`, `maxZ` stats
6. Emits `autolevel:update` event to frontend
7. When all points collected, emits `autolevel:complete`

### Probe State Structure (Server)

```javascript
this.probeState = {
  probedPositions: [],  // [{x, y, z}, ...] — all in mm (work coords)
  probePoints: [],      // [{x, y}, ...] — target grid
  minZ: null,
  maxZ: null,
  config: {             // probe parameters for state recovery
    startX, endX, stepX,
    startY, endY, stepY,
    clearanceZ, startZ, endZ, feedrate
  }
};
```

## Z Compensation Algorithm (`src/server/lib/autolevel.js`)

### Core Functions

#### `createProbeXYPoints(options)` → `[{x, y}, ...]`
Generates a grid of XY probe positions from start/end/step values.

#### `applyProbeCompensation(gcodeStr, probeData)` → compensated G-code string
The main compensation function:

1. **Auto-detects grid spacing** from probe data (minimum non-zero X and Y distances)
2. **Parses each G-code line** using `gcode-parser`
3. **Skips compensation** for: empty lines, G38.x, G5.x, G10, G4.x, G92
4. **Tracks modal state**: G90/G91 (positioning), G20/G21 (units)
5. **For each motion command with coordinates**:
   - Subdivides the segment into smaller pieces (`maxSegmentLength = min(stepX, stepY) / 2`)
   - At each subdivision point, finds 3 closest non-collinear probe points
   - Calculates a plane from those 3 points
   - Interpolates Z offset on that plane
   - Adds interpolated Z to original Z value

#### `subdivideSegment(p1, p2, maxSegmentLength)` → `[{x,y,z}, ...]`
Splits a long move into shorter segments so Z compensation is applied at multiple points along the path. Without this, only endpoints would be compensated, missing surface variation along the travel.

#### `getThreeClosestPoints(pt, probedPositions)` → `[p1, p2, p3]`
Finds the 3 nearest probe points that form a non-degenerate triangle (not collinear). These define the local surface plane.

#### `compensatePoint(pt, probedPositions, units)` → `{x, y, z}`
Planar interpolation:
1. Converts point to mm (probe data is always in mm)
2. Gets 3 closest non-collinear probe points
3. Computes plane normal via cross product
4. Interpolates Z on that plane at (x, y)
5. Adds interpolated Z to original Z
6. Converts back to original units

### Mathematical Approach

The algorithm uses **planar interpolation** (not bilinear):
- For any point (x,y), find the 3 closest probed points that form a triangle
- Fit a plane through those 3 points using cross product of edge vectors
- The Z compensation at (x,y) is the Z value on that plane

This handles irregular surfaces better than simple bilinear interpolation because it adapts to local surface tilt.

### Concrete Example: How G-code is Modified

**Probe data** (PCB 40×30mm, step 10mm):
```
(0, 0)   → Z = -0.05mm
(10, 0)  → Z = -0.12mm
(20, 0)  → Z = -0.08mm
(30, 0)  → Z = -0.03mm
(40, 0)  → Z = -0.10mm
(0, 10)  → Z = +0.02mm
(10, 10) → Z = -0.04mm
...
```

**Original G-code** (assumes perfectly flat surface):
```gcode
G21 G90
G1 X0 Y0 Z-0.1 F100
G1 X40 Y0 Z-0.1        ; 40mm straight cut along X
```

**After compensation**, `G1 X40 Y0 Z-0.1` becomes multiple lines:

```gcode
G1 X5.000 Y0.000 Z-0.185
G1 X10.000 Y0.000 Z-0.220
G1 X15.000 Y0.000 Z-0.200
G1 X20.000 Y0.000 Z-0.180
G1 X25.000 Y0.000 Z-0.165
G1 X30.000 Y0.000 Z-0.130
G1 X35.000 Y0.000 Z-0.155
G1 X40.000 Y0.000 Z-0.200
```

**Why:** The original Z=-0.1 means "0.1mm below the theoretical surface (Z=0)". At point (10, 0) the real surface is at Z=-0.12, so the compensated Z = -0.1 + (-0.12) = -0.22. This maintains a consistent 0.1mm cutting depth regardless of surface warping.

### Processing Rules

| G-code situation | Behavior |
|-----------------|----------|
| Lines without coordinates (M3, G90, comments) | Copied unchanged |
| G38.x, G10, G92, G4.x, G5.x | Copied unchanged (probe, offset, dwell) |
| G91 (relative mode) | Copied unchanged + warning logged |
| G20/G21 | Tracked for unit conversion (all math in mm internally) |
| First line with XYZ | Compensated without subdivision |
| Subsequent lines with XYZ | Subdivided into segments + each compensated |
| Less than 3 probe points | Returns original G-code unchanged |

### Why Subdivision Matters

Without subdivision:
```
A ─────────────────────── B
Z adjusted only at A and B → tool follows a straight line
that may cut too deep or too shallow where surface varies
```

With subdivision (every 5mm when step=10mm):
```
A ── • ── • ── • ── • ── B
Z adjusted at each point → tool follows actual surface contour
```

The `maxSegmentLength = min(stepX, stepY) / 2` ensures enough resolution to capture surface variation in both axes.

### File Size Impact

Compensation significantly increases G-code line count. A 1000-line isolation routing file may become 5000-10000 lines because each long move is split into short segments. This does not affect cutting speed (the firmware interpolates between points), only the data volume transmitted via serial.

## Probe File Format (`.probe`)

Simple text format, one point per line:
```
x y z a b c u v w
0 0 -0.05 0 0 0 0 0 0
10 0 -0.12 0 0 0 0 0 0
20 0 -0.08 0 0 0 0 0 0
0 10 -0.03 0 0 0 0 0 0
...
```

Only x, y, z are used. Additional axes (a, b, c, u, v, w) are stored as zeros for compatibility.

## Frontend ↔ Visualizer Communication (PubSub)

| PubSub Event | Direction | Data |
|-------------|-----------|------|
| `autolevel:showProbeVisualization` | Widget → Visualizer | `{probeData, config: {startX, startY, endX, endY, units, snapX, snapY, interactable}}` |
| `autolevel:hideProbeVisualization` | Widget → Visualizer | — |
| `autolevel:updateProbeVisualization` | Widget → Visualizer | `{config: {startX, startY, endX, endY, units}}` |
| `autolevel:probeAreaUpdated` | Visualizer → Widget | `{startX, startY, endX, endY}` (when user drags in 3D view) |

The `interactable` flag:
- `true` in Setup Probe view (user can drag/resize area in 3D)
- `false` in Probing/Apply views (read-only display)

## 3D Visualization Details (`ProbeVisualization.js`)

### Visual Elements per Phase

#### Setup Phase (`interactable: true`, no probeData)
- Dashed brown rectangle showing probe area boundary
- 4 orange spheres at corners (drag handles for resize)
- Invisible interaction plane (for area drag detection)
- Text labels: "PROBE AREA" (top center), "START" (bottom-left), "END" (top-right)

#### Probing Phase (`interactable: false`, probeData accumulating)
- Colored spheres at each probed position (x, y, z)
- Z-offset numeric labels next to each point
- Triangulated surface mesh (when ≥4 points collected)
- No interactive handles (read-only)

#### Apply Phase (`interactable: false`, probeData complete)
- Same as probing but with full dataset rendered
- Surface mesh shows complete height map

### Color Mapping (Heat Map)

Colors encode Z height relative to probe range:

```javascript
const normalizedZ = (z - minZ) / (maxZ - minZ);  // 0=lowest, 1=highest
color.setHSL(0.33 - normalizedZ * 0.33, 0.8, 0.4);
```

| Relative Z | HSL Hue | Visual Color |
|-----------|---------|-------------|
| Lowest (minZ) | 0.33 | Green |
| Middle | ~0.16 | Yellow |
| Highest (maxZ) | 0.00 | Red |

### Surface Mesh Construction

When ≥4 probe points exist:
1. Extracts unique X and Y coordinates → determines grid dimensions
2. Creates a `"x,y"` → point lookup map
3. For each grid cell with 4 valid corners, creates 2 triangles (`THREE.Face3`)
4. Vertex colors interpolated by Z height
5. Material: `THREE.MeshBasicMaterial` with `vertexColors`, `DoubleSide`, opacity 0.7
6. Result: semi-transparent colored topography surface

### Interactive Drag & Resize System

The ProbeVisualization implements its own raycasting (independent of TrackballControls):

**Hit Detection:**
```javascript
// Zoom-aware threshold: consistent feel at any zoom level
const CORNER_THRESHOLD_PIXELS = 15;
const cornerThreshold = Math.max(10, CORNER_THRESHOLD_PIXELS * getPixelToWorldScale());
```

**Interaction Flow:**
1. `onMouseMove` → `raycastProbeElements()` detects hover on corners or area
2. `onMouseDown` → `startInteraction()`:
   - Disables TrackballControls (prevents camera movement)
   - Records initial bounds and mouse world position
3. During drag:
   - `handleDragArea()` — moves entire area, preserves dimensions, snaps to grid
   - `handleResizeCorner()` — moves one corner, enforces minimum size (10mm or 1")
4. `onMouseUp` → `endInteraction()`:
   - Final snap to grid (`snapX = stepX/2`, `snapY = stepY/2`)
   - Re-enables TrackballControls
   - Publishes `autolevel:probeAreaUpdated` with new bounds

**Coordinate Conversion:**
- `screenToWorld(clientX, clientY)` — intersects mouse ray with Z=0 plane at group's Z level
- Uses `group.localToWorld()` / `group.worldToLocal()` for correct pivot offset handling
- CombinedCamera requires syncing sub-camera matrixWorld from parent for correct raycasting

**Cursor Feedback:**
- Over area → `cursor: move`
- Over corner 0 (bottom-left) → `cursor: sw-resize`
- Over corner 1 (bottom-right) → `cursor: se-resize`
- Over corner 2 (top-right) → `cursor: ne-resize`
- Over corner 3 (top-left) → `cursor: nw-resize`

### Positioning in Scene

The probe visualization group is positioned in the same frame as the cutting tool:
```javascript
// In Visualizer.jsx:
updateProbeVisualizationPosition() {
  // probeViz.group.position = -pivotPoint
  // This aligns it with grid, axes, and limits
}
```

All probe coordinates are in **work coordinates** (same as what the user sees in the DRO).

### Real-Time Updates During Probing

Each time a probe point is collected:
1. Controller emits `autolevel:update` → Widget receives event
2. Widget appends point to `probedPositions[]` state
3. Widget publishes `showProbeVisualization` with updated array
4. Visualizer calls `updateProbeData(probeData)`:
   - Removes old spheres and surface mesh
   - Redraws all points with current color scale
   - Recreates surface mesh with new triangulation
5. Scene re-renders → user sees point appear in real time

### Grid Snap Behavior

During drag/resize, values snap to half the probe step size:
```javascript
snapToGridX(value) {
  const gridSize = this.config.snapX || 5;  // snapX = stepX / 2
  return Math.round(value / gridSize) * gridSize;
}
```

This ensures probe area boundaries align with the probe grid points.

## State Recovery

If the browser refreshes during/after probing:
1. On `componentDidMount`, widget calls `controller.command('autolevel:getProbeState')`
2. Server returns current `probeState` (data persists in controller memory)
3. Widget restores view, progress, and visualization

## Typical PCB Milling Workflow

1. Mount PCB blank on spoilboard
2. Attach Z-probe wire (one to bit, one to copper surface)
3. Set XY zero at PCB corner
4. Set Z zero on copper surface
5. Open Autolevel widget → "Start New Probe"
6. Configure grid to cover PCB area (e.g., 0→80mm X, 0→60mm Y, step 5mm)
7. Run test probe to verify connectivity
8. Start full probing (generates ~200+ G38.2 commands for a typical PCB)
9. Review height map — typical deviation is 0.05-0.3mm
10. Load isolation routing G-code (from FlatCAM, KiCad, etc.)
11. Click "Apply to G-code" — Z values are compensated
12. Run the compensated G-code — traces cut at uniform depth

## Key Design Decisions

- **All probe data stored in mm** regardless of machine units ($13) — simplifies math
- **Planar interpolation** (3-point plane fit) rather than bilinear grid — handles non-grid data
- **Segment subdivision** at half the grid step — balances accuracy vs. G-code size
- **First probe at half speed** — safety measure for unknown surface
- **State persists on server** — survives page refresh, multi-client
- **Works with all firmware** — same logic in Grbl/Marlin/Smoothie/TinyG controllers
