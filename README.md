# RadarSim

Interactive 3D radar simulation with GPU-accelerated radar cross-section (RCS) computation. Visualizes radar beams, target reflections, and polar RCS cuts in real time. Althought the intent is to be physics accurate, this is really just a playtoy for me to learn about radar, GPU physics/grpahics acceleration and Qt.

<video src="Docs/2026-05-25.mp4" controls width="100%"></video>

## Features

- **3D radar scene** with adjustable sphere radius, azimuth, and elevation
- **Multiple beam types**: Conical, Sinc, Phased Array, Single Ray (diagnostic)
- **Solid targets**: Cube, Cylinder, Sphere, Aircraft — with position, rotation, and scale controls
- **GPU-accelerated RCS ray tracing** via OpenGL 4.3+ compute shaders, BVH-accelerated (SAH, 12-bin)
- **2D polar RCS plot** (dBsm) along azimuth or elevation cuts with adjustable plane offset and slice thickness
- **Reflection lobes**, **RCS heat map** overlay, and **multi-bounce ray path** visualization (Path or Physics mode)
- **GPU ray-traced shadows** from the same RCS pipeline (shadow map sampled in beam fragment shader)
- **Radar-angle edge shading** on targets, with crease-edge detection for cleaner silhouettes
- **Floating Controls and Configuration windows** with named profile save/load, auto-saved on exit
- **Pop-out windows** for the 3D scene and polar plot via Shift+Double-Click (FBO texture sharing)

## Requirements

- **Qt 6.x** (currently tested with 6.11.1) — Core, Gui, Widgets, OpenGLWidgets
- **OpenGL 4.6 Core Profile** (4.3 minimum, for compute shaders)
- **CMake 3.14+**
- **C++17** compiler (MSVC, GCC, or Clang)
- Cross-platform: Windows, Linux, macOS

## Build

The Qt install path is supplied via the `QPATH` environment variable. Set it once (e.g. `E:\Qt\6.11.1\msvc2022_64`) and CMake will pick it up.

```bash
cmake --preset Qt-Debug      # or Qt-Release
cmake --build out/build/debug
```

On Windows, Qt runtime DLLs are auto-deployed via `windeployqt` as a post-build step.

See [`CLAUDE.md`](CLAUDE.md) for full Qt-version-management notes and bash/MSVC env caveats.

## Controls

### Mouse

| Action | Effect |
|---|---|
| Left drag | Orbit the scene |
| Middle drag | Pan |
| Scroll | Zoom |
| Left double-click | Reset view |
| Shift + double-click | Pop out to a separate window |

### UI panels

- **Controls** (left): radar pose, target pose/scale, RCS slicing plane
- **Configuration** (right): display toggles, beam type, ray trace mode, visualization options, target type
- **View** menu (main window): show/hide the floating windows and 3D / polar panes

## Architecture

Component-based architecture with `RadarGLWidget` as the host. Event-driven rendering (no continuous loop) — updates trigger on mouse/slider events. RCS compute runs synchronously in `paintGL()`.

See [`Docs/architecture.md`](Docs/architecture.md) for the threading model and GPU pipeline, [`Docs/adding_features.md`](Docs/adding_features.md) for adding beams/targets/controls, and [`Docs/shadow_system.md`](Docs/shadow_system.md) for the GPU shadow implementation.

## Project layout

```
Beam/         Beam geometry and shaders (Conical, Sinc, Phased, SingleRay)
RCS/          Ray-trace types and bounce-effect pipeline
Rendering/    Bounce path visualization
Target/       Solid target shapes (Cube, Cylinder, Sphere, Aircraft)
UI/
  MainWindow/         Main window, controls, 3D scene, RCS pane, pop-out windows
  ConfigurationWindow/ Floating config window and settings manager
  ControlsWindow/      Floating controls window
Common/       Compile-time constants and OpenGL utilities
Docs/         Architecture, patterns, and feature documentation
```

## Status

Active development. Known limitations:

- `ModelManager` intersection testing is a placeholder
- No unit test coverage
- RCS ray tracing outputs to the debug console; UI surface for RCS metrics is in progress
- Requires OpenGL 4.3+ (no fallback for older hardware)
