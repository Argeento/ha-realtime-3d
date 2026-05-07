# Development Guide

How to build `ha-realtime-3d`. This is the canonical sprint plan and local-dev workflow.

## Prerequisites

| Tool | Version | Why |
|---|---|---|
| Node.js | 20+ | Vite, frontend build |
| npm or pnpm | latest | Package manager |
| Python | 3.11+ | Blender add-on dev (Blender bundles its own; only needed for linting outside Blender) |
| Blender | 4.0+ | To use and develop the add-on |
| Home Assistant | any modern version | For end-to-end testing (or use the local mock) |

## Local development workflow

### Frontend in isolation (recommended for fast iteration)

```bash
cd frontend
npm install
npm run dev
```

This starts a Vite dev server with **mocked HA state**. The panel renders in a standalone HTML page (not embedded in HA). Hot reload works on every file change.

The mock loads `examples/fake-hass.json` — a JSON file simulating `hass.states`, `hass.config`, and the WebSocket connection. Edit `fake-hass.json` to test different scenarios:

- A bunch of lights on/off
- Different `latitude` / `longitude`
- Lights with `rgb_color`, `color_temp`, `brightness`
- Missing entities (test unmapped marker rendering)

A demo GLB at `examples/apartment-demo.glb` is loaded by default. To test a real client model: copy it to `examples/your-model.glb` (gitignored unless explicitly added) and set `VITE_MODEL_PATH` env var.

### Frontend embedded in HA (end-to-end)

For integration testing against a real (or local) HA instance:

```bash
cd frontend
npm run build
# produces frontend/dist/ha-3d-panel.js
```

Then on your test HA:

```bash
# On HA host (or via SSH)
mkdir -p /config/www/ha-3d
cp /path/to/dist/ha-3d-panel.js /config/www/ha-3d/

# Add to /config/configuration.yaml:
panel_custom:
  - name: ha-3d
    sidebar_title: 3D View
    sidebar_icon: mdi:home-floor-1
    module_url: /local/ha-3d/ha-3d-panel.js
    config:
      model: /local/ha-3d/models/your-model.glb
      north_offset_deg: 47

# Restart HA
ha core restart  # or via UI
```

Open HA dashboard, click `🏠 3D View` in the sidebar.

### Blender add-on

Install in Blender:

1. Build add-on zip: `bash scripts/build-addon.sh` (produces `release/ha-3d-tools.zip`).
2. Blender → Edit → Preferences → Add-ons → Install from Disk → select the zip.
3. Enable `HA-3D Tools` checkbox.
4. Open a 3D viewport, press `N` to show the sidebar, find the `HA-3D` tab.

For dev iteration without rebuilding:

1. Symlink (or junction on Windows) `blender-addon/` into Blender's user add-ons directory:
   - Linux: `~/.config/blender/4.x/scripts/addons/ha_3d_tools`
   - macOS: `~/Library/Application Support/Blender/4.x/scripts/addons/ha_3d_tools`
   - Windows: `%APPDATA%\Blender Foundation\Blender\4.x\scripts\addons\ha_3d_tools`
2. Edit Python files; in Blender, use F3 → "Reload Scripts" (or restart) to pick up changes.

## Sprint roadmap

Each sprint produces a working artifact. Don't move to the next sprint until the current one's acceptance criteria pass.

### Sprint 0 — Skeleton (1 day)

- [ ] Initialize `frontend/` with Vite + React + TS template.
- [ ] Initialize `blender-addon/` with `__init__.py`, `bl_info`, one dummy operator (`HA3D_OT_validate_model` that prints "TODO" to console).
- [ ] Create `examples/fake-hass.json` stub.
- [ ] Stub `scripts/install.sh` that just echoes "TODO".
- [ ] Stub `scripts/build-addon.sh` that zips `blender-addon/` to `release/ha-3d-tools.zip`.
- [ ] Verify: `npm run dev` shows a hello-world canvas; the dummy add-on shows up in Blender preferences.

### Sprint 1 — Panel + GLB loader (3–5 days)

- [ ] `frontend/src/panel-shell.ts` — `Ha3DPanel extends HTMLElement` with `set hass` setter and ReactDOM root.
- [ ] `frontend/src/App.tsx` — providers, `<Canvas>` shell.
- [ ] `frontend/src/ha/HassProvider.tsx` — bus + `useHaState` hook (works against `examples/fake-hass.json` in dev mode).
- [ ] `frontend/src/scene/Apartment.tsx` — `useGLTF` loader + marker traversal (build the `markers` map).
- [ ] `frontend/src/scene/Camera.tsx` — basic `<OrbitControls>`, no presets yet.
- [ ] Static lighting (ambient + one directional, no sun calc yet).
- [ ] Build a hand-crafted demo GLB in Blender (`examples/apartment-demo.glb`) with markers populated. Just walls + floor + a few light empties.
- [ ] **Acceptance:** open the panel in HA (or local dev page), the demo apartment loads, you can orbit it. Console logs the discovered markers.

### Sprint 2 — Sun + shadows (3–5 days)

- [ ] `frontend/src/scene/Sun.tsx` — SunCalc, `compass.north` reading, `<Sky>`, `<directionalLight castShadow>`.
- [ ] Material swap for `ceiling.*` meshes → `THREE.ShadowMaterial({opacity:0})`.
- [ ] Sanity-check: subscribe to `hass.states['sun.sun']` and `console.warn` on >5° azimuth divergence.
- [ ] LIVE mode auto-tick (60s).
- [ ] Add N8AO + minimal Bloom in EffectComposer.
- [ ] **Acceptance:** with a model that has windows, ceiling, and `compass.north`, the sun moves through the day; shadows fall through windows but not through the (invisible) ceiling.

### Sprint 3 — HA lights (3–5 days)

- [ ] `home-assistant-js-websocket` integration (real HA connection or mock fallback).
- [ ] `frontend/src/scene/HaLight.tsx` — emissive bulb + pointlight + click target sphere.
- [ ] Color helpers: `kelvinToRGB`, `hsToRGB`, RGB pass-through.
- [ ] Brightness → intensity + emissiveIntensity mapping.
- [ ] Bloom luminance threshold tuned so HA bulbs glow without washing the scene.
- [ ] **Acceptance:** Toggle a light in the HA app; in <500 ms the corresponding bulb in 3D lights up with bloom; change color in HA; color reflects in 3D.

### Sprint 4 — Interaction (2–3 days)

- [ ] `<HaLight>` invisible click sphere → `hass.callService('light', 'toggle', ...)`.
- [ ] Hover scale 1.15× via `@react-spring/three`.
- [ ] DOM tooltip in screen corner showing entity / state / brightness / color swatch.
- [ ] Click pulse animation (1.4× → 1.0× over 200 ms).
- [ ] View presets from `view.*` markers + UI pills.
- [ ] `<CameraControls>.setLookAt(...true)` smooth transitions.
- [ ] Time scrubber: LIVE / PREVIEW modes, slider for date and time-of-day.
- [ ] **Acceptance:** Click a bulb → it toggles in HA. Hover → tooltip. Click "Living Room" pill → camera animates to view. Drag scrubber to August 18:00 → see what the sun would do.

### Sprint 5 — Blender add-on (3–5 days)

See [blender-addon.md](blender-addon.md) for full operator spec.

- [ ] N-panel UI in 3D viewport (`HA-3D` tab).
- [ ] 8 operators:
  - [ ] Add Light Marker (modal with entity_id text input)
  - [ ] Add Window Marker
  - [ ] Add Room
  - [ ] Add View Preset (from current viewport camera)
  - [ ] Set North
  - [ ] Mark As Ceiling
  - [ ] Validate Model (full check from `conventions.md`)
  - [ ] Export for HA-3D (DRACO + custom properties preset)
- [ ] Property panel showing `userData` of selected marker, with editable fields per type.
- [ ] Build and ship a properly-marked `examples/apartment-demo.glb` using the add-on.
- [ ] **Acceptance:** Fresh Blender → install add-on → open empty file → use operators to build a tiny apartment with markers → validate (passes) → export → load in panel → looks right.

### Sprint 6 — Installer + docs (2 days)

- [ ] `scripts/install.sh`:
  - HA installation type detection (OS / Container / Core).
  - Download frontend bundle from a GitHub Release.
  - Copy local model file (`--model /path/to.glb`).
  - Idempotent `configuration.yaml` patching (`!include ha-3d.yaml`).
  - `hass --script check_config` validation.
  - HA restart with `--no-restart` opt-out.
- [ ] `scripts/uninstall.sh` — reverse.
- [ ] Polish all `docs/*.md` with screenshots, diagrams, examples.
- [ ] Generate first GitHub Release with bundle artifact.
- [ ] **Acceptance:** SSH into a fresh HA, run the one-liner, panel works.

### Sprint 7 — Polish + edge cases (2–3 days)

- [ ] `usePerformanceMonitor` + tier auto-detect (low/mid/high) → shadow map size, SSAO on/off, DPR cap.
- [ ] Edge case 1: GLB load fail → DOM error overlay.
- [ ] Edge case 2: WebSocket disconnect → "Reconnecting…" overlay + scene freeze.
- [ ] Edge case 3: No `compass.north` and no config → warning badge, default 0.
- [ ] Edge case 4: Marker without HA entity → yellow bulb + warning tooltip.
- [ ] Edge case 5: WebGL2 unsupported → DOM fallback message.
- [ ] `<UnmappedMarkers>` debug panel toggle.
- [ ] **Acceptance:** Test all 5 edge cases manually. No console errors thrown to the user. Performance scales gracefully on a Raspberry Pi tablet.

## Build commands

| Command | What it does |
|---|---|
| `cd frontend && npm run dev` | Vite dev server with mocked HA |
| `cd frontend && npm run build` | Production bundle to `frontend/dist/` |
| `cd frontend && npm run typecheck` | TypeScript no-emit |
| `cd frontend && npm run lint` | ESLint |
| `bash scripts/build-addon.sh` | Zip Blender add-on to `release/ha-3d-tools.zip` |
| `bash scripts/install.sh --help` | Installer usage |

## Testing approach

This project favors **manual integration testing on a real HA**, supplemented by lightweight unit tests for pure logic (color conversion, sun math, marker parsing).

- **Unit tests (Vitest)** — `frontend/src/**/*.test.ts`. Run with `npm test`.
- **No frontend component tests** — UI is too entangled with three.js + browser APIs to mock effectively. Acceptance criteria above are the test plan.
- **Blender add-on tests** — covered by manual `Validate Model` runs against well-formed and intentionally-broken fixtures in `examples/`.

## Versioning

- Frontend, Blender add-on, and installer share a single version number.
- Tag releases as `v<major>.<minor>.<patch>` (e.g. `v1.2.0`).
- GitHub Actions on tag → builds frontend bundle + add-on zip → publishes a GitHub Release with both artifacts.
- `install.sh` defaults to the latest release; `--version v1.2.0` pins.

Pre-MVP: tag is `v0.x.y`. MVP shipped to first client = `v1.0.0`.

## Out of scope reminder

Before starting any feature, check it's in scope. Permanently scoped out:

- Full FPS walking
- Volumetric god rays
- Baked lightmaps
- AR view (WebXR)
- Multi-floor tabs
- Sensors overlay 3D (temperature labels, etc.)
- In-panel light position editor
- HACS distribution
- Hosting/version control of client master models

If unsure: it's in scope only if it appears in this file's sprint list or in [README's roadmap](../README.md).
