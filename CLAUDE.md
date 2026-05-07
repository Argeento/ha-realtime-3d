# CLAUDE.md

Master context document for Claude. Read this first when starting any session in this repo.

## What this project is

**`ha-realtime-3d`** is a custom Home Assistant frontend panel that renders the user's apartment as a real-time 3D model in the browser, with:

1. **Live sun position** — directional light + accurate shadows based on geographic position and current time, computed locally with SunCalc.
2. **Live HA lights** — every light entity in HA appears as an emissive bulb in 3D; turning a light on/off in HA reflects in the 3D scene within ~500ms; brightness/color/temperature are mapped to material/light parameters.
3. **Click-to-toggle** — clicking a bulb in 3D calls `light.toggle` on the corresponding HA entity.
4. **Time scrubber** — preview the apartment at any future date/time ("how will the sun look in the bedroom in August at 18:00?").

The model is delivered as a `.glb` file with a documented set of marker conventions (lights, windows, north direction, ceilings as shadow-only meshes). The model is generated semi-automatically: Claude+Blender (via Blender MCP) scaffolds geometry from architectural plans, then a custom Blender add-on (`HA-3D Tools`, also part of this repo) finalizes markers, validates, and exports.

## Critical business context

**This is an internal tool for a Home Assistant integration company.** The owner installs full HA setups at clients, and `ha-realtime-3d` is offered as a paid premium feature. Consequences:

- The owner/staff control **both** the HA entity_id namespace **and** the GLB markers. Auto-mapping `marker.name === entity_id` is deterministic; "unmapped markers" is a developer-debug feature, not a user-facing recovery flow.
- Models are created by the company, not by end clients. Don't optimize for end-user model uploading.
- The product must run on whatever HA installation the client has (Container, OS, Supervised, Core).
- **Repo is public** under MIT, but **client model files are NOT in this repo** and never enter version control here. They live on each client's HA server (`/config/www/ha-3d/models/`) and possibly on a separate, private repo for company-side master copies (out of scope of this project).

## Tech stack (frozen)

| Layer | Technology |
|---|---|
| HA panel | `panel_custom` (vanilla `HTMLElement` shell) |
| Frontend | React 18 + TypeScript + Vite |
| 3D | three, @react-three/fiber, @react-three/drei |
| Post-process | @react-three/postprocessing (Bloom, N8AO) |
| Animations | @react-spring/three |
| HA bridge | home-assistant-js-websocket |
| Sun calc | suncalc |
| Blender add-on | Python 3, Blender 4.0+ API |
| Installer | bash (`scripts/install.sh`) |

## Repo layout

```
ha-realtime-3d/
├── CLAUDE.md                       # ← you are here
├── README.md                       # public-facing intro
├── LICENSE                         # MIT
├── CONTRIBUTING.md                 # community guidelines
├── .gitignore
├── frontend/                       # React + R3F panel (Sprint 1+)
├── blender-addon/                  # HA-3D Tools (Python, Sprint 5)
├── shared/                         # shared TS/Python constants (Sprint 0+)
├── examples/                       # demo GLB + fake-hass.json
├── scripts/
│   └── install.sh                  # client installer (Sprint 6)
└── docs/
    ├── architecture.md
    ├── conventions.md              # ← canonical GLB marker spec
    ├── development.md              # ← read before writing code
    ├── installation.md
    └── blender-addon.md
```

## Sprint roadmap (frozen)

| # | Goal | Done when |
|---|---|---|
| 0 | Skeleton | Monorepo + Vite skeleton + dummy add-on registered |
| 1 | Panel + GLB loader | Panel opens in HA, model loads, camera orbits |
| 2 | Sun + shadows | `<Sky>` + sunlight + ShadowMaterial ceilings; shadows fall through windows |
| 3 | HA lights | Toggle light in HA app → emissive bulb + bloom appear in 3D |
| 4 | Interaction | Click toggle, hover tooltip, view presets, time scrubber |
| 5 | Blender add-on | 8 operators + property panel + validator + export preset |
| 6 | Installer + docs | SSH + one command on a fresh HA → working panel |
| 7 | Polish + edge cases | Auto-quality detection + 5 must-handle errors |

After Sprint 7 = MVP / Wave 1. See `docs/development.md` for sprint detail and acceptance criteria.

## Product waves

- **Wave 1 (MVP)** — sprints 0–7 above.
- **Wave 2** — per-light cubemap shadows, covers (static), media_player overlays, PBR floor/wall textures, mobile touch controls, brightness slider/color picker.
- **Wave 3** — animated covers (rolling shutters falling).

**Permanently out of scope:** full FPS walking, volumetric god rays, baked AO/lightmaps, AR view (WebXR), multi-floor tabs, sensors overlay 3D, in-panel light position editor, HACS distribution, hosting/version control of client master models (= company decision, not project scope).

## Marker conventions (canonical: `docs/conventions.md`)

Quick reference:

| Name | Type | Purpose |
|---|---|---|
| `light.<entity_id>` | Empty | Point/spot light from HA. `userData={entity, type, intensity, distance, castShadow}` |
| `window.<id>` | Empty | Window opening (hint for skylight detection / future post-effects) |
| `room.<id>` | Empty | Room bounding-box anchor |
| `view.<id>` | Empty (camera-shaped) | Camera preset |
| `compass.north` | Empty | Geographic north — local +Y axis points north |
| `ceiling.*` | **Mesh** | Ceiling — replaced with `ShadowMaterial({opacity:0})` at runtime; invisible to camera, blocks sun rays |

**Auto-mapping rule:** `marker.name === entity_id` (the company controls both ends). Override available in `configuration.yaml` for edge cases.

## DOs and DON'Ts

These are decisions made during the planning grill — locked-in unless explicitly revisited.

### DO

- Use `frameloop="demand"` and call `invalidate()` only on real state change. GPU should idle when nothing moves.
- Compute sun position locally with SunCalc, not from `hass.states['sun.sun']`. The `sun.sun` entity is for sanity-check warnings only.
- Treat `ShadowMaterial({opacity:0})` as the canonical solution for ceilings — they are present in the GLB but never visible.
- Auto-detect GPU tier with `usePerformanceMonitor` and scale shadow map size + post-process accordingly.
- Default `castShadow = false` for HA lights. Sun is the only `castShadow=true` by default. Per-marker opt-in via `userData.castShadow`.
- Click → `light.toggle` immediately, no confirmation modal.
- Hit-test against an invisible ø60 cm sphere around the bulb mesh (the visible bulb is too small for clicking).

### DON'T

- Don't add ceiling fade/cutaway logic — `ShadowMaterial` makes ceilings invisible without per-camera math.
- Don't put HA lights on `castShadow=true` by default — each point light = 6 cubemap renders, mobile dies.
- Don't ship a confirmation modal on light toggle. Toggle is idempotent; click again to undo.
- Don't bake lightmaps. The product's value is real-time response.
- Don't add full FPS walking, volumetric rays, or AR. They're scoped out of every wave.
- Don't commit any client GLB or any client-specific config to this repo. **Public repo, MIT.** Examples folder may contain a synthetic demo apartment only.
- Don't try to autodiscover entities from photos/scans. The electrical project (PDF) is the source of truth for light positions.

## How to develop locally

1. Clone repo.
2. Frontend: `cd frontend && npm install && npm run dev` — runs Vite dev server with `examples/fake-hass.json` mocking the HA bridge. The panel renders in a standalone HTML page (not embedded in HA) for fast iteration.
3. Blender add-on: install `blender-addon/` via Blender → Edit → Preferences → Add-ons → Install from Disk.
4. Test against real HA: `npm run build` produces a bundle → copy to local HA's `/config/www/ha-3d/` → register `panel_custom` in `configuration.yaml`.
5. Use `examples/apartment-demo.glb` as a reference model with all marker types correctly populated.

See `docs/development.md` for full workflow.

## Key files to keep in sync

When you change:
- **Marker conventions** → update `docs/conventions.md` (canonical source) AND any code referencing those constants in `frontend/` and `blender-addon/`. Consider centralizing constants in `shared/` (TS + Python parallel modules) so a rename only happens once.
- **Sprint scope** → update `docs/development.md` and the table in this file.
- **Tech stack** → update both this file and `docs/architecture.md`.

## Polish notes (firma context)

- Klienci to gospodarstwa domowe z pełną instalacją HA wykonywaną przez firmę. Założenie: średni do zaawansowanego klient HA, nie laik.
- Modele 3D pochodzą z planu architektonicznego (PDF/DWG) + projektu instalacji elektrycznej (PDF). Generowane przez Claude+Blender przez Blender MCP, finalizowane przez add-on `HA-3D Tools`.
- Skala biznesowa: jednostki klientów do dziesiątek, nie tysięcy. Optymalizujemy pod ręczną pracę pracownika instalującego, nie pod self-service.
