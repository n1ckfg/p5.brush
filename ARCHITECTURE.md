# Architecture

This document describes the internal architecture of **p5.brush** (v3.3.0): its dual-build design, adapter boundaries, rendering pipelines, GPU shaders, state management, and test infrastructure.

For rendering performance numbers, historical design trade-offs, and open optimization work, see [docs/rendering.md](docs/rendering.md). For standalone user-facing usage, see [docs/standalone.md](docs/standalone.md).

---

## 1. High-Level Overview

`p5.brush` is a WebGL2 drawing library for natural media (pencils, charcoal, markers, custom/image tips, watercolor fills, flat washes, hatching, and massing). It ships two builds from a single shared core:

- **`p5.brush`** (`dist/p5.brush.*`, entry [src/index.p5.js](src/index.p5.js)): integrates with p5.js 2.x in `WEBGL` mode (both global and instance mode, plus `p5.Graphics` and `p5.Framebuffer` targets).
- **`p5.brush/standalone`** (`dist/brush.*`, entry [src/index.standalone.js](src/index.standalone.js)): runs with zero framework dependencies on any WebGL2 `HTMLCanvasElement` or `OffscreenCanvas`.

All drawing follows a **two-stage deferred mask-and-composite architecture**:

1. **Mask Accumulation (GPU):** Strokes, washes, and watercolor layers render into dedicated offscreen WebGL2 mask framebuffers rather than directly onto the destination canvas.
2. **Spectral Compositing (GPU):** When the active color, drawing mode, or render target changes—or at frame end—the compositor snapshots the dirty region of the canvas and mixes the accumulated mask with the background using 38-band Kubelka-Munk spectral color blending.

```mermaid
flowchart TD
    EntryP5["src/index.p5.js\n(p5 build)"] --> Shared["src/index.shared.js\n(Shared Public API)"]
    EntrySA["src/index.standalone.js\n(Standalone build)"] --> Shared

    EntryP5 --> AdapterP5["src/adapters/p5/*\n(p5.js Hooks & Addon)"]
    EntrySA --> AdapterSA["src/adapters/standalone/*\n(WebGL2 Hooks, Frame, Image)"]

    Shared --> Primitives["Geometry & Primitives\ncore/primitives.js · plot.js · polygon.js · flowfield.js"]
    Primitives --> Stroke["Stroke Pipeline\nsrc/stroke/*"]
    Primitives --> Fill["Fill & Wash Pipeline\nsrc/fill/*"]
    Primitives --> Hatch["Hatch & Mass\nsrc/hatch/*"]
    Hatch --> Stroke

    Stroke --> CoreComp["Shared Compositor & State\ncore/color.js · spectral.js · dirty_rect.js · save.js"]
    Fill --> CoreComp

    CoreComp --> Hooks["Runtime Hook Registries\ncore/target.js · runtime.js · renderer_runtime.js\ncore/compositor_runtime.js · stroke/runtime.js"]
    Stroke --> Hooks
    Fill --> Hooks

    AdapterP5 -. registers .-> Hooks
    AdapterSA -. registers .-> Hooks
    Hooks --> GL["WebGL2 Context & Shaders\n(GLSL ES 3.00 via glslify)"]
```

---

## 2. Repository & Build Layout

```text
src/
├── index.p5.js              # p5 build entry: registers p5 adapters + p5.registerAddon
├── index.standalone.js      # Standalone entry: registers standalone adapters + frame/transform exports
├── index.shared.js          # Public API exports common to both builds
├── core/
│   ├── target.js            # Active target state (Cwidth, Cheight, Density, Renderer, Instance) + hooks
│   ├── runtime.js           # Host hooks: angle mode, color parsing, affine transform, draw notification
│   ├── renderer_runtime.js  # Direct WebGL mask bind/unbind and host shader-tracking reset hooks
│   ├── compositor_runtime.js# Compositor hooks + shared 2D canvas & default-FBO blit helpers
│   ├── color.js             # Shared State, Mix compositor state machine, flushActiveComposite(), load()
│   ├── save.js              # WeakMap-backed per-surface brush state stack (push/pop)
│   ├── dirty_rect.js        # Dirty rectangle union, clamp, and expansion helpers
│   ├── spectral.js          # CPU Kubelka-Munk K/S precomputation & OKLab pigment splitting
│   ├── utils.js             # Dual Mulberry32 PRNGs, Simplex noise, trig LUTs, geometry math
│   ├── flowfield.js         # Vector field grid, built-in fields, Position class
│   ├── polygon.js           # Polygon class (vertices, sides, ray intersection, show() dispatch)
│   ├── plot.js              # Plot class (segment/curve path model, pieces(), genPol(), show())
│   ├── primitives.js        # rect, circle, arc, spline, polygon, beginShape/endShape, beginStroke/endStroke
│   └── gl/
│       ├── utils.js         # WebGL2 shader compile/link helper
│       ├── shader.vert      # Fullscreen triangle vertex shader (via gl_VertexID)
│       ├── shader.frag      # Spectral blend shader (compiled 3 ways: wash, BRUSH, WATERCOLOR)
│       ├── lattice_hash.glsl# PCG lattice hash for Worley cells
│       └── value_noise.glsl # Smooth PCG value noise for watercolor & paper
├── stroke/
│   ├── stroke.js            # Brush registry, standard brushes, pressure models, queueing, tip loading
│   ├── gl_draw.js           # Instanced GPU stroke batcher, draw groups, pressure table texture
│   ├── composite.js         # Stroke mask FBO (glMask) lifecycle registered with core/color.js
│   ├── clip.js              # Call-time transform clip matrix uniforms
│   ├── runtime.js           # Stroke adapter hooks (createTipSurface, loadImageTip)
│   ├── path.glsl            # GPU path evaluation mirroring Plot.pieces() / pathPoint()
│   ├── pressure.glsl        # GPU pressure evaluation (linear, bump, custom LUT)
│   ├── dots.vert / .frag    # Point-sprite brush shader (default, spray, marker + nib + paper specks)
│   └── stamps.vert / .frag  # Textured quad stamp shader (image & custom tips)
├── fill/
│   ├── fill.js              # Watercolor polygon growth (Tyler Hobbs method) & look uniform setup
│   ├── gl_fill.js           # Log-domain half-float fill mask, stencil-then-cover, blur & wet-paper passes
│   ├── composite.js         # Fill mask FBO (fillMaskFramebuffer) lifecycle registered with core/color.js
│   ├── wash.js              # Flat solid-color wash API & Polygon/Plot prototype extensions
│   ├── fan.vert / .frag     # Stencil-then-cover triangle fan shader
│   ├── blur.frag            # Half-res separable dual-width Gaussian blur
│   ├── wet.frag             # Half-res wet-in-wet paper wetness stamp shader
│   └── paper_height.glsl    # Procedural canvas-space paper height map
├── hatch/
│   ├── hatch.js             # Active-edge scanline hatching (evenodd / nonzero) + hatchStyle()
│   └── mass.js              # Layered arc-gesture & experimental scribble massing
└── adapters/
    ├── p5/                  # p5.js host implementation (addon, target, runtime, renderer, compositor, stroke)
    └── standalone/          # Standalone host implementation (target, runtime, renderer, compositor, frame, image, stroke)
```

### Bundling (`rollup.config.js`)

Rollup builds 6 bundles across the two entry points (`src/index.p5.js` → `dist/p5.brush.*`, `src/index.standalone.js` → `dist/brush.*`), each in **UMD** (`.js`), **CJS** (`.cjs`), and **ESM** (`.esm.js`) formats with sourcemaps:

- **Dependencies:** `@rollup/plugin-node-resolve` bundles the single runtime dependency (`simplex-noise`).
- **Shaders:** `rollup-plugin-glslify` inlines `.vert`/`.frag` shaders and `#pragma glslify` imports (`.glsl`) at build time. Because `glslify` renames `u`-suffixed integer literals inside nested required modules, shared GLSL modules (`value_noise.glsl`, `lattice_hash.glsl`) use `uint(...)` casts instead of `123u`.
- **Minification:** ESM and CJS use Terser with `module: true, toplevel: true`, whereas UMD omits `module`/`toplevel` so top-level `var` declarations do not leak into the browser global scope when loaded via `<script>`.

---

## 3. Adapter Seam & Host Isolation

Core modules never import `p5` or assume a browser DOM canvas directly. Instead, host-specific capabilities are injected at startup through **five narrow hook registries**:

| Hook Registry | Responsibility | p5 Adapter (`src/adapters/p5/`) | Standalone Adapter (`src/adapters/standalone/`) |
| :--- | :--- | :--- | :--- |
| **`core/target.js`** | Active target resolution, dimensions (`Cwidth`, `Cheight`), `Density`, instance switching, active FBO detection | `target.js`: Resolves `p5` global/instance sketch, `p5.Graphics`, or active `p5.Framebuffer`; tracks nested lifecycle `ActiveInstanceStack` | `target.js`: Manages `HTMLCanvasElement` / `OffscreenCanvas` WebGL2 contexts (`antialias: false`, `preserveDrawingBuffer: true`) cached in a `WeakMap`; provides `createCanvas()` |
| **`core/runtime.js`** | Angle mode, color creation, current 2D affine matrix, draw notifications | `runtime.js`: Reads `renderer.angleMode()`, calls `renderer.color()`, extracts 2D affine matrix from `_renderer.uModelMatrix.mat4` | `runtime.js`: Owns `DEGREES`/`RADIANS`, internal transform stack (`push`/`pop`/`translate`/`rotate`/`scale`), and CSS/RGB/array `Color` parser (with dual-sentinel validation) |
| **`core/renderer_runtime.js`** | Binding/unbinding offscreen mask FBOs for raw WebGL draws and syncing host GL state | `renderer.js`: Suspends active p5 FBO (`_beforeEnd`/`_beforeBegin`), restores p5 viewport/clipping, resets `_curShader`/`_cachedBlendMode`/`_isBlending` | `renderer.js`: Binds/unbinds FBO, restores viewport and premultiplied source-over blend state |
| **`core/compositor_runtime.js`** | Creating FBOs, compiling blend shaders, snapshotting destination (`u_source`), running scissored blend pass, clearing targets | `compositor.js`: Uses `renderer.createFramebuffer()`, `renderer.createShader()`, flushes p5's draw queue (`_renderer.flushDraw()`), blits default FBO or draws p5 FBO via `image()`, runs blend pass via `renderer.rect()` | `compositor.js`: Creates native WebGL2 FBOs (`RGBA8` or `RGBA16F` via `EXT_color_buffer_float`, optional `DEPTH24_STENCIL8`), caches uniform locations & texture units, blits default FBO via `gl.blitFramebuffer()`, draws fullscreen triangle (`gl.drawArrays(TRIANGLES, 0, 3)`) |
| **`stroke/runtime.js`** | Creating custom tip drawing surfaces and loading image tips | `stroke.js`: Uses `createGraphics(500, 500)` and `createImage()` | `stroke.js`: Provides a minimal Canvas2D-backed surface mimicking p5 drawing methods (`rect`, `circle`, `beginShape`, `loadPixels`, etc.) |

### Host Lifecycle Differences

- **p5 build (`src/adapters/p5/addon.js`):** Registers via `p5.registerAddon`:
  - `presetup` / `predraw` activate the current p5 instance on the stack.
  - `postsetup` / `postdraw` flush pending composites (`flushActiveComposite()`) only when the active `Renderer` belongs to that sketch, preventing unrelated multi-instance sketches from interfering with each other.
  - Wraps `p5.Framebuffer.prototype.end` to flush pending brush work before the framebuffer unbinds.
  - Wraps `push()`/`pop()` to mirror brush state via `core/save.js`, and wraps `randomSeed()`/`noiseSeed()` to keep p5 and `p5.brush` PRNG/noise streams synchronized.
- **Standalone build (`src/adapters/standalone/frame.js`, `image.js`):**
  - Explicit `brush.render()` flushes pending masks and dries watercolor wetness. A `notifyDraw` hook schedules a one-shot `requestAnimationFrame` warning if drawing occurred without calling `render()`.
  - `brush.clear(color?)` resets pending mask state and clears the default framebuffer directly.
  - `brush.image(source, x, y, w?, h?)` flushes pending brush work first so images composite in exact draw order, caches textures for immutable sources (`ImageBitmap`, `HTMLImageElement`) in a `WeakMap`, and reuses a scratch texture for mutable sources (`HTMLCanvasElement`, `OffscreenCanvas`, `ImageData`).

---

## 4. State Management, PRNG, and Geometry Model

### Drawing State & `push()` / `pop()`

All active style state lives on the shared `State` object exported by [src/core/color.js](src/core/color.js):

- `State.stroke` (`color`, `weight`, `type`, `isActive`, `opacity`, `clip`)
- `State.fill` (`color`, `opacity`, `bleed_strength`, `texture_strength`, `border_strength`, `direction`, `angle`, `softness`, `scatter`, `split`, `isActive`)
- `State.wash` (`color`, `opacity`, `isActive`)
- `State.hatch` (`isActive`, `dist`, `angle`, `options`, `hBrush`)
- `State.mass` (`isActive`, `brush`, `color`, `options`)
- `State.field` (`isActive`, `current`, `wiggle`)

[src/core/save.js](src/core/save.js) stores saved snapshots in a `WeakMap` keyed by drawing surface (`owner`), so interleaved p5 instances and internal compositor `renderer.push()`/`pop()` calls cannot corrupt each other's stacks.

### Randomness, Noise & Trig (`src/core/utils.js`)

- **Dual Mulberry32 PRNGs:** `rng` (internal rendering: `rr`, `randInt`, `gaussian`, `weightedRand`) and `rng2` (geometry/user-facing `random()`, `rr2`, `randInt2`, flow fields), seeded together via `seed(s)` using a SplitMix64-style uint32 finalizer.
- **`seedHash()` & Re-seed Hooks:** `seedHash()` exposes a deterministic hash of the current seed for GPU procedural features (paper grain, marker specks, fill Gaussian pools) without consuming draws from the main PRNG stream. `_onSeed()` / `_onNoiseSeed()` let modules (like `flowfield.js`) lazily discard cached seed-dependent data.
- **Dual 2D Simplex Noise:** `noise` and `noise2` via `simplex-noise`, reseeded by `noiseSeed(s)`.
- **Pre-warmed Trig LUTs:** `cos()`, `sin()`, and `cossin()` read from 1,440-entry `Float32Array` lookup tables (0.25° resolution).

### Geometry, Prototype Extensions & Dispatch Order

`p5.brush` uses two core geometry abstractions:

- **`Polygon`** ([src/core/polygon.js](src/core/polygon.js)): closed list of vertices and edges with cached segment intersection.
- **`Plot`** ([src/core/plot.js](src/core/plot.js)): ordered sequence of segments (`type: "segments"` or `"curve"`) storing angles, lengths, cumulative lengths (with monotone forward-scan + binary-search lookup), and per-vertex pressures.
  - `Plot.pieces(x, y, scale)` converts segments into straight runs or constant-curvature circular arcs for direct GPU evaluation (`pathPoint()` mirrored in `src/stroke/path.glsl`).
  - `Plot.genPol(x, y, scale, side)` walks the plot through `Position` (incorporating any active flow field) to sample a `Polygon` for fills, washes, hatches, and masses.

To avoid circular dependencies, feature modules extend `Polygon.prototype` and `Plot.prototype` with `.draw()`, `.fill()`, `.wash()`, `.hatch()`, and `.mass()`. Primitives (`rect`, `circle`, `arc`, `spline`, `beginShape`/`endShape`, `polygon`) construct a `Plot` or `Polygon` and call `.show()`, which always renders active layers in fixed back-to-front order:

```text
wash  →  fill  →  mass  →  hatch  →  stroke
```

### Flow Fields (`src/core/flowfield.js`)

Vector fields are 2D grids of `Float32Array` angles spanning `[-0.5 * Cwidth, 1.5 * Cwidth] × [-0.5 * Cheight, 1.5 * Cheight]` at `resolution = Cwidth * 0.01`. Grids are generated lazily on first use, automatically invalidated on canvas resize or `seed()`/`noiseSeed()`, and normalized internally to degrees. `Position` maps transformed canvas coordinates into grid cells (`colIdx`, `rowIdx`) and advances along `(fieldAngle * wiggle) - plotAngle`.

---

## 5. Rendering Pipelines

```mermaid
flowchart LR
    subgraph StrokePath["Stroke Pipeline (src/stroke)"]
        S1["stroke.js\nPieces + Pressure Model\n(or CPU walk if field active)"]
        S2["gl_draw.js\n29-word Instanced Records\n23 Step Groups · Scattered Order"]
        S3["dots.vert/frag (POINTS)\nor stamps.vert/frag (TRIANGLES)"]
        S4["glMask (RGBA8 FBO)\nA = coverage · R = extra ink"]
        S1 --> S2 --> S3 --> S4
    end

    subgraph FillPath["Fill & Wash Pipeline (src/fill)"]
        F1["fill.js (Hobbs Growth)\nor wash.js (Single Poly)"]
        F2["gl_fill.js (fan.vert/frag)\nStencil-then-Cover Nonzero\n2× (fill) or 4× (wash) Jitter"]
        F3["fillMaskFramebuffer (RGBA16F)\nR = log paint · B = silhouette"]
        F4["blur.frag (Half-res RGBA16F)\nDual-σ Separable Blur"]
        F5["wet.frag (Half-res RGBA16F)\nWet-in-Wet Buffer"]
        F1 --> F2 --> F3
        F3 -. watercolor only .-> F4
        F4 -. after composite .-> F5
    end

    subgraph Comp["Shared Compositor (core/color.js + shader.frag)"]
        C1["Blit Destination Dirty Rect\n→ blendSourceFramebuffer"]
        C2["shader.frag (Scissored Pass)\n38-band Kubelka-Munk Mix\n(base | BRUSH | WATERCOLOR)"]
        C3["Active Destination\n(Canvas or p5.Framebuffer)"]
        C1 --> C2 --> C3
    end

    S4 --> C2
    F3 --> C2
    F4 -. u_blur .-> C2
    F5 -. u_wet .-> C2
```

### 5.1 Stroke Pipeline (`src/stroke/`)

1. **Brush & Tip Management (`stroke.js`):**
   - Registers 11 standard brushes (`pen`, `rotring`, `2B`, `HB`, `2H`, `cpencil`, `pastel`, `crayon`, `charcoal`, `spray`, `marker`) plus user-defined brushes via `brush.add()`.
   - Custom tips rasterize into a 500×500 2D surface (100×100 centered user units scaled ×5); both custom and image tips pass through `T.imageToWhite()`, converting luminance into alpha on a white RGB mask so the GPU can tint them cleanly.
   - Pressure definitions normalize into three GPU models (`pressure.glsl`):
     - `PRESSURE_LINEAR` (0): linear ramp across a record (used for zero-length end caps).
     - `PRESSURE_BUMP` (1): asymmetric bell curve with per-stroke randomized peak, width, and exponent.
     - `PRESSURE_CUSTOM` (2): array or function curves sampled into a 257-texel row of an `R32F` texture (`u_pressureTable`), modulated per stroke by warp, stretch, offset, and tilt.

2. **GPU Record Batching (`gl_draw.js`):**
   - Straight lines and `Plot` curves are passed directly as analytical pieces (`x, y, heading, turn, length, pressure, pressureSlope`) and split into instanced records of up to `RECORD_STEPS = 1024` fine steps (29 `float`/`uint` words per record).
   - When a flow field is active, `fieldPieces()` walks the path on the CPU into straight pieces of up to 4 logical px (≤40 fine steps) because each step's heading depends on the cell the previous step landed in.
   - Consecutive strokes join the same GPU batch when target, color, transform, clip, brush type, tip key, rotation mode, and marker nib match. Per-stroke parameters (`weight`, `scatter`, `sharpness`, `grain`, `alpha`, `seed`) travel inside each instance record.
   - Records are bucketed into **23 step-count groups** (multiples of 8 up to 64, multiples of 64 up to 1,024) and drawn with `gl.drawArraysInstanced`. Within each group, steps execute in a coprime golden-ratio scattered order (`step = slot * stride mod n`) so consecutive dots do not serialize on the same destination pixels during blending.

3. **Shaders & Mask Accumulation:**
   - **Dots (`dots.vert` / `dots.frag`, `gl.POINTS`):** Handles `default` (grain probability test + anisotropic Gaussian scatter), `spray` (disc cloud of `ceil(grain / p)` dots), and `marker` (jittered round or flat chisel nib SDF + canvas-space paper specks + resting-nib dome). Enforces a minimum 0.5 logical px footprint and scales alpha by `footprint² / raster²` so ink density stays consistent across pixel densities (density 2 is the reference).
   - **Stamps (`stamps.vert` / `stamps.frag`, `gl.TRIANGLES`):** Expands each step into a rotated 2-triangle quad sampling the tip texture.
   - **Clipping (`clip.js`):** Evaluates the clip rectangle in the fragment shader using the inverse of the affine matrix captured when `brush.clip()` was called.
   - **Mask Blending:** Renders into `Renderer.glMask` (`RGBA8`) with `blendFuncSeparate(ONE, ONE, ONE_MINUS_DST_ALPHA, ONE)`: alpha accumulates source-over coverage while the red channel additively accumulates marker extra ink (stochastically dithered to 8-bit).

### 5.2 Fill & Wash Pipeline (`src/fill/`)

1. **Log-Domain Mask (`gl_fill.js`, `fan.vert` / `fan.frag`):**
   - Uses a full-resolution `RGBA16F` half-float framebuffer (`fillMaskFramebuffer`) with a `DEPTH24_STENCIL8` attachment (requires WebGL2 `EXT_color_buffer_float`).
   - Instead of standard alpha blending, each polygon layer additively accumulates log-domain paint:
     $$\text{mask}.r = \sum -\ln(1 - \alpha), \qquad \text{coverage} = 1 - e^{-\text{mask}.r}$$
     Because addition is commutative, layer draw order does not affect coverage. Untrimmed watercolor outline layers also write to `mask.b` (the silhouette channel), so interior trim/scatter layers shade the wash without shifting its outer boundary.
   - Concave and self-intersecting polygons render without CPU triangulation via **stencil-then-cover triangle fans** (winding-number `INCR_WRAP`/`DECR_WRAP` pass followed by `NOTEQUAL 0` cover pass that resets stencil to `0`). Sub-pixel jitter provides antialiasing (2 samples for watercolor layers, 4 rotated-grid samples for flat washes).
   - `groupPolygons()` assigns disjoint polygons (tested by device-pixel AABBs) to shared draw levels so non-overlapping washes batch into the same stencil/cover draw calls while preserving per-pixel order where polygons overlap.

2. **Watercolor Fills (`fill.js`, `blur.frag`, `wet.frag`, `paper_height.glsl`):**
   - **Geometry:** `FillPoly` implements Tyler Hobbs' recursive midpoint displacement with per-vertex bleed modifiers, inward-bowing trims, sparse scatter polygons, and a vertex cap (`GROW_MAX_VERTS = 2024` scaled by bleed strength). Of the 20-step schedule, 7 evenly spaced layers are drawn, skipping the finest growth subdivision to avoid saw-tooth artifacts.
   - **Blur Pass (`blur.frag`):** A separable 2-pass Gaussian blur runs at half resolution (`fillBlurTargets[0..1]`, `RGBA16F`) strictly scissored to the dirty rect + margin. A single pass computes two widths simultaneously: wide `σ` (`r` = inside paint, `a` = inside fraction) for body/rims and narrow `σ/2` (`b` = silhouette) for the edge iso-line.
   - **Composite Pass (`WATERCOLOR` variant of `shader.frag`):** Evaluates the organic look in image space from the mask, blur, and wetness textures:
     - *Edge:* signed distance to the blurred silhouette iso-line, perturbed by multi-scale fBM and fixed canvas-space paper grain (`paper_height.glsl`, 1.26 logical px), blended with lost edges and `fillBleed()` softness.
     - *Rim & Interior:* coffee-ring rim band, tonal drift along flow direction, optional pools, drops, blooms, granulation in paper valleys, and patch-gated Worley cell-wall reticulation.
     - *Pigment Separation:* `splitPigment()` (`core/spectral.js`) rotates the fill color ±30° × `split` in OKLab into two pigments (A and B) whose K/S spectra mix across the wash.
   - **Wet-in-Wet (`wet.frag`):** After each watercolor fill composites, its blurred silhouette stamps `(wetness, wetness * fillIndex)` into a half-resolution `RGBA16F` buffer (`fillWetTarget`). Subsequent fills in the same frame read `wetness * 0.45^(age - 1)` to feather and creep into still-wet areas. `Mix.afterFlush` resets the index and dries the paper on every frame flush or target change, keeping frames stateless.

3. **Flat Washes (`wash.js`):**
   - Queues a single 4×-jittered polygon into `fillMaskFramebuffer` using the base (non-watercolor) `shader.frag` variant. Consecutive same-color washes accumulate and flush together on color/mode change or frame end.

### 5.3 Hatching & Massing (`src/hatch/`)

- **Hatching (`hatch.js`):** Rotates one or more polygon contours into scanline space, sorts edges by minimum Y, and runs an active-edge sweep supporting `"evenodd"` (default) and `"nonzero"` fill rules. Expands resulting spans with optional endpoint jitter (`rand`), geometric spacing growth (`gradient`), and alternating-direction serpentine connectors (`continuous`), then draws each segment through `stroke.js` (temporarily swapping in `hatchStyle()` if set).
- **Massing (`mass.js`):** Temporarily configures brush, hatch, and wiggle state, then builds layered hand-filled value:
  - *Default arc mode:* Generates up to 3 jittered copies of the base polygon (controlled by `strength`), extracts hatch segments, optionally splits segments, projects a shared exterior pivot anchor onto each segment's perpendicular bisector, verifies arc containment via 7-point winding checks, and draws curved strokes via `arc()`.
  - *Experimental scribble mode (`style: "scribble"`):* Scatters noise-steered multi-pass sinusoidal sweeps across a cell grid, optionally aligned to nearby polygon edges via doubled-angle averaging, and clips each sweep into polyline `Plot` runs.

---

## 6. Shared Compositor & Spectral Mixing

[src/core/color.js](src/core/color.js) coordinates all compositing through the `Mix` singleton:

1. **Lazy Flushing (`Mix.blend(color, isLast)`):**
   - Tracks `isBlending`, `isBrush` (`true` = stroke mask, `false` = fill mask, `null` = idle), `justChanged`, and `cachedColor`.
   - Same-color consecutive strokes or washes keep accumulating into their mask without triggering a composite pass.
   - Whenever the color changes, `isBrush` flips, a watercolor fill finishes (`Mix.blend(color, true)`), `brush.load()` switches targets, `brush.image()` draws, or `flushActiveComposite()` runs at frame end, `Mix.applyShader()` executes.

2. **Dirty-Rect Scissored Composite (`Mix.applyShader`):**
   - Invokes `beforeBrushMaskAccess` (`flushStrokes`) or `beforeFillMaskAccess` (`flushFill`) so any queued GPU geometry is rasterized into the mask before reading it.
   - Computes the padded, clamped device-pixel `dirtyRect` (falls back to full target when compositing strokes into an active `p5.Framebuffer`).
   - Copies the dirty region of the current destination into `Renderer.blendSourceFramebuffer` (`blitSourceToFramebuffer`) to avoid feedback loops while sampling `u_source`.
   - Computes the pigment's 38-band K/S array and CIE luminance once on the CPU via `pigmentTerms()` ([src/core/spectral.js](src/core/spectral.js)) — plus a second pigment pair for watercolor fills.
   - Runs one of three compiled variants of [src/core/gl/shader.frag](src/core/gl/shader.frag) under `gl.SCISSOR_TEST`:
     - **Base (`shaderProgram`):** Wash compositing with a 3×3 edge-gradient boost and single-pigment spectral mix (`spectral_mix_pigment`).
     - **`#define BRUSH` (`brushShaderProgram`):** Stroke compositing; falls back to full GPU `spectral_mix` when `maskAlpha > 0.7` or marker `extraInk > 0` because high-density ink darkens the pigment itself.
     - **`#define WATERCOLOR` (`watercolorShaderProgram`):** Full image-space watercolor evaluation + two-pigment `spectral_mix_pigments`.
   - Clears the mask (scissored to its dirty rect for fills, full clear for strokes) and resets dirty tracking.

---

## 7. Testing, Benchmarks & Developer Tools

- **Automated E2E Suite (`npm test`):** Runs `npm run build` followed by headless Chromium tests via Playwright (`test/e2e/`):
  - `bugs.mjs`: Regression suite covering core/stroke/fill/hatch/transform/color edge cases (`test/e2e/bug-cases.js`).
  - `offscreen.mjs`: `p5.Graphics`, `p5.Framebuffer`, and standalone `OffscreenCanvas` targets.
  - `smoke.mjs`: Smoke checks across both builds.
  - `packaging.mjs`: Verifies UMD/ESM/CJS exports and global-leak protection.
- **Performance & Visual Measurements (`test/e2e/harness.mjs`):**
  - `npm run measure:bench -- --angle=metal` (`bench.mjs`): Profiles GPU workloads (`lines`, `hatch`, `mass`, `fill`, `fillLarge`, `fillMany`, `wash`, `fillHighBleed`) with WebGL2 call instrumentation; baselines live in `test/e2e/baselines/`.
  - `npm run measure:density` (`density.mjs`): Checks ink coverage consistency across pixel densities 1, 2, and 3.
  - `node test/e2e/fill-sheet.mjs`: Generates watercolor contact sheets for visual comparison.
- **Interactive Test Pages & Tools (`npm run serve`):**
  - `test/p5/` and `test/standalone/` provide side-by-side browser test pages (visual suite, transforms, push/pop, angle modes, fills, hatching, washes, multi-instance p5, and live paint prototype).
  - `tools/brush-maker.html` and `tools/flowfield-maker.html` are standalone interactive design tools for authoring `brush.add()` and `brush.addField()` configs.
