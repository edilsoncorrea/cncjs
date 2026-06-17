---
inclusion: manual
---

# 3D Visualizer System

## Overview

The Visualizer widget (`src/app/widgets/Visualizer/`) renders a real-time 3D view of the CNC workspace using Three.js 0.103. It shows the coordinate grid, machine limits, cutting tool position, G-code toolpath, and probe visualization.

## Architecture

```
Visualizer.jsx (main orchestrator)
├── Three.js Scene
│   ├── CombinedCamera (perspective + orthographic)
│   ├── TrackballControls (orbit, pan, zoom)
│   ├── Group (scene content, offset by pivotPoint)
│   │   ├── CoordinateAxes (X red, Y green, Z blue)
│   │   ├── GridLine (floor grid)
│   │   ├── TextSprite (axis labels, grid numbers)
│   │   ├── Cuboid (machine limits — dashed wireframe)
│   │   ├── CuttingTool (3D cylinder) or CuttingPointer (cone)
│   │   ├── GCodeVisualizer (toolpath lines)
│   │   └── ProbeVisualization (probe area + surface mesh)
│   └── Lights
├── Viewport (camera fitting logic)
└── PivotPoint3 (scene centering)
```

## Key Files

| File | Purpose |
|------|---------|
| `Visualizer.jsx` | Main component — creates scene, manages objects, handles events |
| `GCodeVisualizer.js` | Parses G-code into colored line geometry |
| `ProbeVisualization.js` | Probe area boundary, surface mesh, interactive drag/resize |
| `CoordinateAxes.js` | X/Y/Z axis lines with colors |
| `GridLine.js` | Floor grid with major/minor lines |
| `Cuboid.js` | Wireframe box for machine limits |
| `CuttingPointer.jsx` | React component for tool tip indicator |
| `TextSprite.js` | Canvas-based text rendered as sprite (always faces camera) |
| `PivotPoint3.js` | Manages scene offset to keep viewport centered |
| `Viewport.js` | Camera FOV/zoom calculation to fit content |
| `helpers.js` | Bounding box, STL loader, texture loader utilities |
| `renderer.jsx` | Wraps Visualizer with UI controls |
| `index.jsx` | Widget shell (header, toolbar, state management) |

## Scene Setup

### Renderer
```javascript
this.renderer = new THREE.WebGLRenderer({
  autoClearColor: true,
  antialias: true,
  alpha: true
});
```

### Camera
Uses a custom `CombinedCamera` (perspective + orthographic in one):
- Perspective: FOV 70, near 0.001, far 2000
- Orthographic: FOV 35, near 0.001, far 2000
- Initial distance: 200mm from origin
- Switchable via `camera.toOrthographic()` / `camera.toPerspective()`

### Controls
`TrackballControls` for mouse interaction:
- Left button: rotate (or pan, based on camera mode)
- Right button: zoom
- Middle button: pan
- Min distance: 1, Max distance: 2000

### Coordinate Systems
Two coordinate system groups are maintained (Imperial and Metric), toggled by unit state:
- Grid spacing: 10mm (metric) or 25.4mm (imperial = 1 inch)
- Grid extends to machine profile limits or default 600mm
- Axis lines extend to full grid extent
- Grid line numbers shown as TextSprites

## Pivot Point System

The `PivotPoint3` controls where the scene is "centered" for camera orbit:

| Scenario | Pivot | Effect |
|----------|-------|--------|
| No G-code, machine profile set | Profile center XY | Orbit around machine center |
| G-code loaded | G-code bounding box center | Orbit around toolpath center |
| No G-code, no profile | (0, 0, 0) | Orbit around origin |

All scene objects are positioned at `machineCoords - pivotPoint` so the pivot sits at Three.js world origin.

## G-Code Visualization (`GCodeVisualizer.js`)

### Rendering
Uses the `gcode-toolpath` library to interpret G-code:
1. Parses G-code string line by line
2. For each motion command, generates vertices:
   - `addLine(modal, v1, v2)` — linear moves (G0, G1)
   - `addArcCurve(modal, v1, v2, v0)` — arcs (G2, G3) subdivided into 30 points
3. Colors by motion type:
   - **G0** (rapid): Green
   - **G1** (feed): Blue
   - **G2/G3** (arc): Deep Sky Blue
   - Default: Light Grey

### Progress Tracking
```javascript
setFrameIndex(frameIndex)
```
- `frames[]` maps G-code line index → vertex index
- As lines are sent to machine, completed vertices are grayed out
- Creates a visual progress indicator in the 3D view

### Geometry
Uses `THREE.Geometry` with `THREE.Line`:
- `vertexColors: THREE.VertexColors` for per-segment coloring
- Single draw call for entire toolpath (efficient)

## Probe Visualization (`ProbeVisualization.js`)

### Elements
1. **Boundary rectangle** — dashed brown line showing probe area
2. **Corner handles** — orange spheres at 4 corners (draggable)
3. **Interaction plane** — invisible mesh for area drag detection
4. **Labels** — "PROBE AREA", "START", "END" text sprites
5. **Probe points** — colored spheres at each probed position
6. **Z-offset labels** — numeric labels showing Z deviation
7. **Surface mesh** — triangulated colored surface from probe data

### Color Mapping
Probe points and surface use HSL color based on Z height:
- Green (H=0.33): lowest Z (deepest)
- Yellow → Red (H→0): highest Z (tallest)
- Range normalized between minZ and maxZ of collected data

### Surface Mesh
When ≥4 probe points exist:
1. Identifies unique X and Y coordinates → grid dimensions
2. Creates vertices at each probe point's (x, y, z)
3. Triangulates adjacent grid cells (2 triangles per cell)
4. Vertex colors interpolated by Z height
5. Rendered as transparent double-sided mesh (opacity 0.7)

### Interactive Drag/Resize
When `interactable: true`:
- **Raycasting** detects mouse over corners or area (pixel-distance threshold, zoom-aware)
- **Corner drag** resizes the probe area (snapped to grid)
- **Area drag** moves entire probe area (preserves dimensions)
- **TrackballControls disabled** during drag to prevent camera movement
- On release, snaps to grid and publishes `autolevel:probeAreaUpdated`

### Coordinate Handling
- Probe visualization positioned at `workPosition - pivotPoint` (same frame as cutting tool)
- All internal coordinates are in machine units (mm or inches based on G20/G21)
- `screenToWorld()` intersects mouse ray with Z=0 plane at group's Z level

## Camera Presets

| View | Camera Position |
|------|----------------|
| Top | Z+ looking down |
| 3D | Isometric angle |
| Front | Y- looking at XZ plane |
| Left | X- looking at YZ plane |
| Right | X+ looking at YZ plane |

## Real-Time Updates

### Position Update Flow
1. Socket.IO `controller:state` event → Redux store update
2. Widget receives new `machinePosition` / `workPosition` via props
3. `componentDidUpdate` detects position change
4. Calls `updateCuttingToolPosition()` → moves tool mesh
5. Calls `updateProbeVisualizationPosition()` → repositions probe overlay
6. `updateScene()` triggers re-render

### Animation Loop
When `isAgitated` is true (spindle running):
- `requestAnimationFrame` loop at 60fps
- Rotates cutting tool mesh at configured RPM
- Normal operation: render only on state changes (efficient)

## Performance Considerations

- Single `THREE.Line` with all vertices (one draw call for entire toolpath)
- Throttled resize handler (32ms = ~30fps)
- Scene only re-rendered on state changes (no continuous animation unless spindle active)
- `TextSprite` uses canvas 2D → texture (GPU-accelerated)
- Probe visualization reuses geometry (updates vertices in place)

## PubSub Events (Visualizer Subscriptions)

| Event | Source | Action |
|-------|--------|--------|
| `resize` | Window/layout | Resize renderer |
| `autolevel:showProbeVisualization` | Autolevel widget | Show/update probe overlay |
| `autolevel:hideProbeVisualization` | Autolevel widget | Hide probe overlay |
| `autolevel:updateProbeVisualization` | Autolevel widget | Update bounds/config |
| `gcode:load` | GCode widget | Load and render toolpath |
| `gcode:unload` | GCode widget | Remove toolpath |

## Machine Profile Integration

When a machine profile is set in the workspace store:
- Creates `Cuboid` (dashed wireframe) showing machine limits
- Rebuilds grid/axes to match profile dimensions
- Centers pivot on profile work area
- Updates on profile change (live)
