# ha-realtime-3d

> Real-time 3D apartment view for Home Assistant — with live sun shadows and live lights.

A custom Home Assistant frontend panel that renders your home as a 3D model in the browser. Live sunlight from your geographic location, live lamp states from your HA entities, and a time scrubber to preview the apartment at any future date.

**Status:** Pre-MVP. Active development. Not yet packaged for general release.

## Features (Wave 1 / MVP)

- 🌅 **Live sun position** — geographic position + current time → directional light + cast shadows in your apartment.
- 💡 **Live HA lights** — every `light.*` entity appears as an emissive bulb in 3D. Toggle in the HA app → see it light up in 3D within ~500ms. Brightness, RGB, and color temperature mapped to material parameters.
- 👆 **Click to toggle** — click a bulb in 3D, the corresponding HA light toggles.
- ⏰ **Time scrubber** — preview your home at any future date and time.
- 🎨 **Multiple camera presets + free orbit** — defined per-model in Blender, smooth transitions.
- 🏠 **Per-room geometry, no manual cutaway** — ceilings exist in the GLB but are invisible (`ShadowMaterial`); they block sunlight without obstructing the view.
- 📦 **Self-hosted** — model and assets live on your HA server. No external services, no cloud, no telemetry.

## Roadmap

- **Wave 1 (MVP, in development)** — features above.
- **Wave 2** — per-light cubemap shadows, covers (static), media_player overlays, PBR textures, mobile touch controls, brightness slider/color picker.
- **Wave 3** — animated rolling shutters.

**Out of scope:** full FPS walking, volumetric god rays, baked lightmaps, AR view, multi-floor tabs, sensors overlay, in-panel light editor, HACS distribution.

## Architecture

```
Home Assistant ──▶ panel_custom (HTMLElement)
                       │
                       ▼
                React + R3F panel
                       │
                       ├──▶ GLB loader  ──▶ marker traversal
                       │                     ├─ light.*    → HaLight component
                       │                     ├─ window.*   → window markers
                       │                     ├─ ceiling.*  → ShadowMaterial swap
                       │                     ├─ view.*     → camera presets
                       │                     └─ compass.*  → north reference
                       │
                       ├──▶ SunCalc (lat/lon from hass.config + datetime)
                       │       ▼
                       │     <Sky> + <directionalLight castShadow>
                       │
                       └──▶ home-assistant-js-websocket
                               │
                               ▼
                            useHaState(entity_id) → live emissive bulbs
```

See [docs/architecture.md](docs/architecture.md) for detail.

## Project structure

```
ha-realtime-3d/
├── frontend/                       # React + R3F panel
├── blender-addon/                  # HA-3D Tools (Python add-on for Blender 4+)
├── shared/                         # shared TS/Python constants
├── examples/                       # demo GLB + fake-hass.json for local dev
├── scripts/install.sh              # client installer (curl | bash)
└── docs/                           # architecture, conventions, dev, install
```

## Quick install (when MVP ships)

```bash
ssh root@your-ha
curl -sSL https://raw.githubusercontent.com/<owner>/ha-realtime-3d/main/scripts/install.sh \
  | bash -s -- \
      --client myhome \
      --model /path/to/your-model.glb \
      --north 47
```

This will:
1. Detect your HA installation type (OS / Container / Core).
2. Copy the frontend bundle to `<config>/www/ha-3d/`.
3. Copy your model to `<config>/www/ha-3d/models/`.
4. Register the panel in `configuration.yaml` (idempotent).
5. Validate config and restart HA.

See [docs/installation.md](docs/installation.md) for full instructions.

## Creating a model

`ha-realtime-3d` ships with a Blender 4+ add-on (`HA-3D Tools`) that:

- Adds operators for inserting markers (lights, windows, rooms, views, north).
- Validates your model against the marker conventions before export.
- Exports a properly-configured `.glb` with all needed `userData` fields.

See [docs/blender-addon.md](docs/blender-addon.md).

## Development

```bash
git clone https://github.com/<owner>/ha-realtime-3d.git
cd ha-realtime-3d/frontend
npm install
npm run dev
```

Local dev runs the panel in a standalone HTML page with mocked HA state (`examples/fake-hass.json`), no real HA needed.

See [docs/development.md](docs/development.md).

## License

MIT — see [LICENSE](LICENSE).

## Contributing

Issues welcome. Pull requests for non-trivial changes — please open a discussion first. See [CONTRIBUTING.md](CONTRIBUTING.md).
