# CLAUDE.md - RadarSim Project Guide

## Project Overview

RadarSim is a Qt-based 3D radar simulation application written in C++17 with OpenGL 4.6 core rendering. It visualizes radar beams with interactive controls, featuring a floating Configuration window and a component-based architecture supporting multiple beam types. Includes GPU-accelerated ray tracing for radar cross-section (RCS) calculations.

- **Qt Version**: Qt 6.x (currently 6.11.1; version driven by `$QPATH` env var — see Build Commands)
- **OpenGL**: 4.6 Core Profile (requires 4.3+ for compute shaders used in RCS ray tracing)
- **Build System**: CMake 3.14+
- **Platform**: Cross-platform (Windows, Linux, macOS)

## Build Commands

```bash
# Configure (from project root)
cmake --preset Qt-Debug      # Debug build
cmake --preset Qt-Release    # Release build

# Build (post-build step auto-deploys Qt DLLs via windeployqt)
cmake --build out/build/debug
cmake --build out/build/release
```

**From bash**: configure/build need the MSVC env loaded. Easiest: run from VS's *Developer PowerShell* (env is pre-loaded). MSYS rewrites quoted Windows paths when invoking `cmd //c`, so bash one-liners that call `VsDevCmd.bat` or `vcvars64.bat` directly are unreliable; if you need a bash-driven configure, write a small `.cmd` helper that calls `VsDevCmd.bat -arch=x64 -no_logo` then `cmake --preset ...`, and run it via `cmd //c ".\helper.cmd"`.

**Qt version management**:
- `$QPATH` env var drives Qt discovery — `CMakeLists.txt` prepends it to `CMAKE_PREFIX_PATH` before `find_package`, overriding any hardcoded `QTDIR` in presets
- `windeployqt` runs as a POST_BUILD custom command; it follows the same Qt `find_package` located, so deploy can't drift from link target
- To bump Qt: update `QPATH` (or just `QVER` if `QPATH` uses `%QVER%`) → delete `out/build/<config>` → reconfigure + build (`find_package` caches, so stale build dirs won't pick up the new Qt)
- Verify `%QVER%` expands: `echo $env:QPATH` in a fresh PowerShell should print the resolved path, not literal `%QVER%`. If literal, re-set via System Properties GUI (not `setx`) so it stores as `REG_EXPAND_SZ`
- `QVER` is not read by `CMakeLists.txt`; it reaches the build only via `%QVER%` expansion inside `QPATH`. Only `QPATH` is read by CMake
- **Do not put `$env{...}` references in `CMakeUserPresets.json`** — Qt VS Tools regenerates that file and reverts substitutions. Env-var-driven config belongs in `CMakeLists.txt` or `CMakePresets.json`

## Project Structure

```
RadarSim/
├── main.cpp                           # Entry point, OpenGL 4.6 Core context setup
├── Common/
│   ├── Constants.h                    # Compile-time constants (see Constants section)
│   └── GLUtils.h                      # OpenGL error checking utilities
├── UI/
│   ├── MainWindow/
│   │   ├── RadarSim.h/.cpp            # Main window with menu bar, manages floating windows
│   │   ├── Controls/                  # Self-contained control panel widgets
│   │   │   ├── RadarControlsWidget.h/.cpp    # Radar controls (radius, theta, phi)
│   │   │   ├── TargetControlsWidget.h/.cpp   # Target controls (position, rotation, scale)
│   │   │   └── RCSPlaneControlsWidget.h/.cpp # RCS plane controls (cut type, offset, thickness)
│   │   ├── RadarPane/                 # 3D radar scene
│   │   │   ├── RadarGLWidget.h/.cpp          # QOpenGLWidget, component host
│   │   │   ├── RadarSceneWidget.h/.cpp       # Scene container
│   │   │   ├── Camera/CameraController.h/.cpp
│   │   │   ├── Sphere/SphereRenderer.h/.cpp      # Sphere/grid/axes
│   │   │   ├── RadarSite/RadarSiteRenderer.h/.cpp # Radar site dot
│   │   │   ├── Cones/ReflectionRenderer.h/.cpp   # Reflection lobes
│   │   │   ├── HeatMap/HeatMapRenderer.h/.cpp    # RCS heat map overlay
│   │   │   ├── SlicingPlane/SlicingPlaneRenderer.h/.cpp # Visualize sampling plane
│   │   │   └── Debug/DebugRayRenderer.h/.cpp     # Debug ray visualization
│   │   ├── RCSPane/
│   │   │   ├── Compute/               # GPU compute shader ray tracing
│   │   │   │   ├── RCSTypes.h                # GPU-aligned structs (Ray, BVHNode, Triangle, HitResult)
│   │   │   │   ├── RCSCompute.h/.cpp         # OpenGL 4.3+ compute shader ray tracer
│   │   │   │   └── BVHBuilder.h/.cpp         # SAH Bounding Volume Hierarchy
│   │   │   ├── Sampling/
│   │   │   │   ├── RCSSampler.h              # Abstract RCS sampling interface
│   │   │   │   ├── AzimuthCutSampler.h/.cpp  # Horizontal plane cut sampling
│   │   │   │   └── ElevationCutSampler.h/.cpp# Vertical plane cut sampling
│   │   │   └── PolarPlot/PolarRCSPlot.h/.cpp # 2D polar RCS plot widget
│   │   └── PopOutPane/                # Pop-out window support
│   │       ├── PopOutWindow.h/.cpp
│   │       ├── FBORenderer.h/.cpp            # FBO for pop-out texture sharing
│   │       └── TextureBlitWidget.h/.cpp      # Displays FBO texture in pop-out window
│   ├── ConfigurationWindow/           # Floating configuration window + settings storage
│   │   ├── ConfigurationWindow.h/.cpp        # Floating config (display/beam/viz toggles)
│   │   ├── AppSettings.h/.cpp                # Settings manager with profile support
│   │   ├── BeamConfig.h                      # Beam parameters
│   │   ├── CameraConfig.h                    # Camera state
│   │   ├── SceneConfig.h                     # Scene options
│   │   └── TargetConfig.h                    # Target parameters
│   └── ControlsWindow/                # Floating controls window (hosts Controls widgets)
│       └── ControlsWindow.h/.cpp
├── Beam/                              # Beam geometry + shaders
│   ├── RadarBeam.h/.cpp               # Base beam class (VAO/VBO/shaders)
│   ├── BeamController.h/.cpp          # Component wrapper for beams
│   ├── ConicalBeam.h/.cpp             # Simple cone geometry (uniform intensity)
│   ├── PhasedArrayBeam.h/.cpp         # Array beam with side lobes
│   ├── SincBeam.h/.cpp                # Sinc² pattern with intensity falloff
│   └── SingleRayBeam.h/.cpp           # Diagnostic single-ray for bounce visualization
├── RCS/                               # Ray tracing types and bounce effects
│   ├── RayTraceTypes.h                # RayTraceMode enum, BounceState struct
│   ├── BounceEffect.h                 # Abstract bounce effect interface
│   └── BounceEffectPipeline.h/.cpp    # Pipeline for chaining bounce effects
├── Rendering/
│   └── BounceRenderer.h/.cpp          # Multi-bounce ray path visualization
├── Target/                            # Solid target visualization (for RCS calculations)
│   ├── WireframeShapes.h              # WireframeType enum
│   ├── WireframeTarget.h/.cpp         # Base target class (GL_TRIANGLES, edge detection)
│   ├── WireframeTargetController.h/.cpp # Component wrapper
│   ├── Shapes/                        # Target shape implementations
│   │   ├── CubeWireframe.h/.cpp       # Solid cube (6 faces, 12 triangles)
│   │   ├── CylinderWireframe.h/.cpp   # Solid cylinder (caps + sides)
│   │   ├── AircraftWireframe.h/.cpp   # Solid fighter jet model
│   │   └── SphereWireframe.h/.cpp     # Geodesic sphere (icosahedron subdivision)
│   └── Model/ModelManager.h/.cpp      # Model loading component
└── Docs/                              # Detailed documentation
    ├── architecture.md                # Threading model, GPU pipeline, component patterns
    ├── optimization_patterns.md       # Future async/threading optimizations
    ├── adding_features.md             # How to add beams, targets, controls, components
    ├── ui_patterns.md                 # Slider sync, window layouts, Qt patterns
    └── shadow_system.md               # GPU shadow implementation details
```

## Architecture

The project uses a component-based architecture. See `Docs/architecture.md` for full details.

**Components** (owned by `RadarGLWidget`):
- **SphereRenderer**: Sphere, grid lines, and axes
- **RadarSiteRenderer**: Radar site position dot
- **BeamController**: Radar beam rendering (Conical, Sinc, Phased, SingleRay)
- **CameraController**: View transformations, mouse interaction, inertia
- **WireframeTargetController**: Solid target shapes for RCS (with radar angle-based edge shading)
- **RCSCompute**: GPU ray tracing for radar cross-section
- **ReflectionRenderer**: RCS reflection lobe visualization
- **HeatMapRenderer**: RCS heat map overlay on target surface
- **SlicingPlaneRenderer**: Visualize the RCS sampling plane (azimuth/elevation cut)
- **DebugRayRenderer**: Debug ray visualization
- **BounceRenderer**: Multi-bounce ray path visualization
- **AzimuthCutSampler / ElevationCutSampler**: RCS sampling along azimuth/elevation cuts
- **FBORenderer**: Offscreen framebuffer for pop-out windows

**Event-Driven Rendering**: No continuous render loop. Updates triggered by mouse/slider events. RCS computation runs synchronously in `paintGL()`.

## Coding Conventions

### Naming
- Member variables: trailing underscore (`radius_`, `showBeam_`)
- Slots: `on*` prefix (`onRadiusSliderValueChanged`)
- Qt signals: descriptive action names (`beamUpdated`, `positionChanged`)

### Qt Patterns
- Use `blockSignals()` to prevent circular updates between sliders/spinboxes
- Parent-child hierarchy for automatic memory cleanup
- `Q_OBJECT` macro required for signal/slot support

### OpenGL Patterns
- Use `QOpenGLFunctions_4_5_Core` for type-safe GL calls
- VAO/VBO/EBO pattern for geometry
- Shader sources stored as `std::string_view` members

### Critical OpenGL Rules

**Dynamic Geometry Buffers**: Use raw `GLuint` buffer IDs instead of `QOpenGLBuffer` for geometry that changes at runtime. `QOpenGLBuffer::allocate()` can only be called once.

**Context Requirements**: Never call OpenGL functions from constructors - GL context isn't ready. Use `geometryDirty_` flag to defer GPU uploads.

**Deferred Beam Type Changes**: Beam type changes must be deferred to `paintGL()` where GL context exists. Deleting a beam outside GL context leaks resources.

**Signal Connections for Animation**: Components with timers (e.g., inertia) must connect to `update()`:
```cpp
connect(cameraController_, &CameraController::viewChanged,
        this, QOverload<>::of(&QWidget::update));
```

## Key Files for Common Tasks

| Task | Files |
|------|-------|
| Add new beam type | `Beam/RadarBeam.h` (enum), new class, factory in `createBeam()` |
| Add new solid target | `Target/WireframeShapes.h` (enum), new class, factory in `createTarget()` |
| Modify radar controls | `UI/MainWindow/Controls/RadarControlsWidget.cpp`, `UI/MainWindow/RadarSim.cpp` |
| Modify target controls | `UI/MainWindow/Controls/TargetControlsWidget.cpp`, `UI/MainWindow/RadarSim.cpp` |
| Modify RCS plane controls | `UI/MainWindow/Controls/RCSPlaneControlsWidget.cpp`, `UI/MainWindow/RadarSim.cpp` |
| Configuration options | `UI/ConfigurationWindow/ConfigurationWindow.cpp`, `UI/MainWindow/RadarSim.cpp` |
| Change rendering | `UI/MainWindow/RadarPane/RadarGLWidget.cpp` (`paintGL()`), component `render()` methods |
| Adjust camera | `UI/MainWindow/RadarPane/Camera/CameraController.cpp` |
| RCS ray tracing | `UI/MainWindow/RCSPane/Compute/RCSCompute.cpp`, `BVHBuilder.cpp` |
| RCS sampling / polar plot | `UI/MainWindow/RCSPane/Sampling/{Azimuth,Elevation}CutSampler.cpp`, `UI/MainWindow/RCSPane/PolarPlot/PolarRCSPlot.cpp` |
| Reflection lobes | `UI/MainWindow/RadarPane/Cones/ReflectionRenderer.cpp` |
| RCS heat map | `UI/MainWindow/RadarPane/HeatMap/HeatMapRenderer.cpp` |
| Debug ray visualization | `UI/MainWindow/RadarPane/Debug/DebugRayRenderer.cpp` |
| Bounce visualization | `Rendering/BounceRenderer.cpp`, `RCS/BounceEffectPipeline.cpp` |
| Pop-out windows | `UI/MainWindow/PopOutPane/{PopOutWindow,FBORenderer,TextureBlitWidget}.cpp` |
| Add compile-time constant | `Common/Constants.h` |
| Add saved setting | `UI/ConfigurationWindow/*Config.h`, `AppSettings.cpp`, `UI/MainWindow/RadarSim.cpp` |

See `Docs/adding_features.md` for detailed how-to guides with code examples.

## Settings/Configuration System

- **Session Persistence**: State auto-saved on exit, restored on next launch
- **Named Profiles**: Save/load multiple named configurations
- **File Storage**: `%APPDATA%/RadarSim/` (Windows) or `~/.config/RadarSim/` (Linux/macOS)
- **Namespace**: Config classes use `RSConfig` namespace to avoid conflict with `RadarSim` class

## RCSCompute (GPU Ray Tracing)

GPU-accelerated ray tracing for RCS via beam-target intersection. Uses OpenGL 4.3 compute shaders.

**GPU-aligned Data Structures:**
```cpp
struct Ray       { vec4 origin, direction; };                    // 32 bytes
struct BVHNode   { vec4 boundsMin, boundsMax; };                  // 32 bytes
struct Triangle  { vec4 v0, v1, v2; };                            // 48 bytes
struct HitResult { vec4 hitPoint, normal, reflection; uint ids; };// 64 bytes
```

**BVH Construction**: Surface Area Heuristic (SAH), 12-bin binning, max leaf size 4 triangles.

See `Docs/architecture.md` for threading model and GPU pipeline details.

## Shadow System

GPU ray-traced shadows from RCSCompute. Shadow map texture (64x157) stores hit distances. Beam fragment shader samples and discards fragments behind hit points.

See `Docs/shadow_system.md` for implementation details and GLSL code.

## Bounce Visualization

**SingleRay Beam Type**: Diagnostic mode that traces a single ray from radar toward target, useful for understanding multi-bounce behavior.

**BounceRenderer**: Visualizes ray paths including reflections. Supports two modes:
- **Path Mode**: Shows geometric ray paths (bounce locations connected by lines)
- **Physics Mode**: Applies physical ray tracing with reflection/refraction

**Configuration**: Enable "Show Bounces" in Configuration window. Select Path/Physics mode via radio buttons.

**Files**: `Beam/SingleRayBeam.h/.cpp`, `Rendering/BounceRenderer.h/.cpp`, `RCS/BounceEffectPipeline.h/.cpp`

## Target Edge Shading

Targets use radar angle-based edge shading: faces perpendicular to the radar direction appear darker, enhancing silhouette visibility. Combined with crease edge detection that only renders structural edges (where adjacent face normals differ >10°).

**Implementation**: Fragment shader calculates `dot(normal, toRadar)` and applies `smoothstep(0.0, 0.4, radarDot)` darkening factor.

## UI Layout

- **Controls Window** (LEFT): Radar, target, RCS plane sliders. Fixed width 270px.
- **Configuration Window** (RIGHT): Display/beam/viz toggles.
- **0.5 Increment Sliders**: Slider range is 2x actual. Use `blockSignals()` for sync.
- **Double-click reset**: Event filter in `RadarSim::eventFilter()` resets to `Constants::Defaults`.

See `Docs/ui_patterns.md` for full code examples and window layouts.

## Mouse Controls

| Button | Action |
|--------|--------|
| **Left Mouse** | Rotate/orbit the scene |
| **Middle Mouse** | Pan the scene |
| **Scroll Wheel** | Zoom in/out |
| **Left Double-Click** | Reset view to default |
| **Shift+Double-Click** | Pop out to separate window |

## Pop-Out Windows

Both 3D scene and polar plot support pop-out via **Shift+Double-Click**. Uses FBO texture sharing to avoid NVIDIA driver crashes when reparenting QOpenGLWidget on Windows.

- `Qt::AA_ShareOpenGLContexts` enabled in `main.cpp`
- FBO resizes dynamically to match pop-out window
- Shift+Double-Click in pop-out closes it

## Coordinate System

- **World Coordinates**: Z-up (mathematical convention)
- Spherical: (radius, theta, phi) where theta=azimuth, phi=elevation
- Conversion in `RadarSiteRenderer::sphericalToCartesian()` and `RadarGLWidget::sphericalToCartesian()`

## Constants

All compile-time constants are in `Common/Constants.h` under the `RadarSim::Constants` namespace. Most are flat (`kBVHMaxLeafSize`, `kShadowMapWidth`, etc.); a few are grouped into sub-namespaces: `Defaults`, `Colors`, `Lighting`, `View`, `UI`.

## Dependencies

- **Qt 6.x**: Core, Gui, Widgets, OpenGLWidgets
- **Qt 5.x fallback**: Core, Gui, Widgets, OpenGL
- **System OpenGL**: opengl32 (Windows), GL (Linux), OpenGL.framework (macOS)

No external libraries beyond Qt - all math via `QMatrix4x4`, `QVector3D`, `QQuaternion`.

## Debugging Tips

- OpenGL debug context enabled in `main.cpp`
- Qt message pattern: `[%{time yyyy-MM-dd HH:mm:ss}]`
- Use `qDebug()` for logging
- Check `initializeOpenGLFunctions()` return value

## README Demo GIF

The README embeds a demo GIF (`Docs/demo.gif`). GitHub's README renderer **does not** resolve `<video src="relative/path.mp4">` — the sanitizer accepts the tag but won't load repo-relative sources. Only GitHub-hosted `user-attachments` URLs render inline as video. A GIF in the repo always renders.

To regenerate from a screen recording (requires `ffmpeg` on PATH):

```bash
# Two-pass palette method. Adjust -t (duration), scale=WIDTH, and fps as needed.
ffmpeg -y -t 20 -i Docs/source.mp4 \
  -vf "fps=12,scale=1200:-1:flags=lanczos,palettegen=stats_mode=diff" \
  Docs/_palette.png

ffmpeg -y -t 20 -i Docs/source.mp4 -i Docs/_palette.png \
  -lavfi "fps=12,scale=1200:-1:flags=lanczos [x]; [x][1:v] paletteuse=dither=bayer:bayer_scale=5" \
  Docs/demo.gif

rm Docs/_palette.png
```

Target under ~10 MB for snappy README load. Quality knobs: `bayer_scale=3` (sharper, larger) or `dither=sierra2_4a` (best quality, ~30–50% larger).

## Known Technical Debt

1. ModelManager intersection testing is placeholder
2. No unit test coverage
3. RCS ray tracing only outputs to debug console (no UI display)
4. RCS contribution calculation not yet implemented
5. OpenGL 4.3 required - no fallback for older hardware
6. Some shader-embedded constants cannot use C++ constexpr
