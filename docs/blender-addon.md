# HA-3D Tools — Blender Add-on

The Blender add-on that ships in `blender-addon/` and is used to author models for `ha-realtime-3d`. Without it, every model author has to memorize the marker conventions in [conventions.md](conventions.md) and place markers manually. With it, marker placement is one click and validation is automatic.

## Audience

This document is for the company staff who finalize models in Blender after Claude+Blender (via Blender MCP) has scaffolded geometry from a PDF plan. It's also a reference for `ha-realtime-3d` developers extending the add-on.

## Installation

```
Blender → Edit → Preferences → Add-ons → Install...
  → select release/ha-3d-tools.zip
  → enable the "HA-3D Tools" checkbox
```

After install, press `N` in the 3D viewport to show the sidebar. A new tab labeled `HA-3D` appears.

For development (instead of installing the zip), symlink `blender-addon/` into Blender's addons directory:
- Linux: `~/.config/blender/4.x/scripts/addons/ha_3d_tools`
- macOS: `~/Library/Application Support/Blender/4.x/scripts/addons/ha_3d_tools`
- Windows: `%APPDATA%\Blender Foundation\Blender\4.x\scripts\addons\ha_3d_tools`

## Operators

All operators live under the `HA-3D` N-panel tab.

### Add Light Marker

Inserts a `light.<entity_id>` Empty at the 3D cursor.

**Modal fields:**
- `entity_id` — text input, e.g. `light.kitchen_ceiling`. The `light.` prefix is auto-added if missing.
- `type` — dropdown: `point` / `spot` / `area`. Default `point`.
- `intensity` — float, default 100.
- `distance` — float (meters), default 8.

After insertion:
- Empty is named `light.<entity_id>` (with the prefix).
- `userData` populated: `entity`, `type`, `intensity`, `distance`.
- Display type set to Sphere (point) or Single Arrow (spot) for visual clarity.

### Add Window Marker

Inserts a `window.<id>` Empty at the 3D cursor.

**Modal fields:**
- `id` — text input, e.g. `kitchen_north`. Final name is `window.kitchen_north`.
- `width` — float (meters), optional.
- `height` — float (meters), optional.
- `skylight` — boolean, default false.

Empty is oriented with local `+Y` outward. Adjust rotation manually if needed.

### Add Room

Inserts a `room.<id>` Empty at the 3D cursor.

**Modal fields:**
- `id` — text input, e.g. `kitchen`.
- `label` — display name, optional. Defaults to capitalized id.

### Add View Preset

Captures the current 3D viewport camera and saves it as a `view.<id>` Empty (camera-shaped).

**Modal fields:**
- `id` — text input, e.g. `default`, `living_room`.
- `label` — display name shown in the panel UI.
- `order` — integer for sorting in the UI; lower numbers come first.

The Empty is positioned at the current viewport eye, oriented along the viewport view direction (camera looks along local `-Z`, glTF convention).

To capture different angles: rotate the viewport, then run this operator with a new `id`.

### Set North

Inserts (or updates if it already exists) a single `compass.north` Empty.

**Modal fields:**
- `north_angle` — degrees, clockwise from world `+Y`. Default 0.
- (Or: place the Empty manually first, then run this operator to validate it's the only one.)

The empty's local `+Y` axis points toward geographic north in the model's coordinate system.

### Mark As Ceiling

Takes the currently-selected mesh(es) and:
- Sets `userData.shadowOnly = True`.
- (Optional) Renames to `ceiling.<roomname>` if the user provides a room id.

Use this after modeling the apartment with regular materials. The frontend will replace these meshes' material with `ShadowMaterial({opacity:0})` at runtime — they remain in the file as full geometry but render invisibly.

### Validate Model

Walks the entire scene and checks against the conventions in [conventions.md](conventions.md):

- Exactly one `compass.north` exists?
- Every `light.*` marker has `userData.entity` (or a name matching the format)?
- Every `light.*` `userData.type` is valid?
- At least one `view.*` exists?
- No mesh has both `userData.shadowOnly === True` and a non-`ceiling.*` name?
- AABB diagonal between 5 m and 50 m?
- No texture > 4096 px?

Output: a panel that lists each check with a green ✓ or red ✗. Failed checks include a line number / object name to jump to. Click on a failed item to select the offending object in the viewport.

### Export for HA-3D

Wraps Blender's glTF exporter with a fixed preset:

- Format: glTF Binary (`.glb`).
- DRACO compression: enabled (mesh compression level 6).
- Custom Properties: enabled (so `userData.*` is preserved).
- Y-up: forced (glTF convention).
- Apply Modifiers: enabled.
- Selected Objects only: disabled (export entire scene).
- Animations: disabled (no animations in MVP; will enable in Wave 3 for shutters).

The operator runs `Validate Model` first; if validation fails, export is blocked.

Default output path: `<blend file directory>/<blend file name>.glb`. Can be overridden in the file dialog.

## Property panel

When a marker (Empty starting with `light.`, `window.`, `room.`, or `view.`) is selected, the `HA-3D` N-panel shows an editor for its `userData` fields.

For `light.*`:
- `entity_id` (text)
- `type` (dropdown)
- `intensity` (float slider)
- `distance` (float slider, meters)
- `angle` (float slider, degrees) — only for spot
- `castShadow` (checkbox)

Edits persist to the Empty's Custom Properties.

For `view.*`:
- `label` (text)
- `fov` (degrees, slider)
- `order` (integer)
- `Recapture from current viewport` button (re-records position/rotation from the current viewport).

## Workflow example

Starting from a Claude+Blender-scaffolded geometry (just walls, floors, ceilings, openings):

1. Open the .blend in Blender 4+.
2. Press `N`, switch to the `HA-3D` tab.
3. **Set North**: enter the building's orientation (degrees clockwise from world +Y). Default 0 if the model was modeled north-aligned.
4. **Mark As Ceiling**: select all ceiling meshes (use a Collection if Claude organized them) → click. They get `userData.shadowOnly = True`.
5. **Add Light Marker** for each fixture from the electrical project. Place the 3D cursor at the fixture position; modal asks for `entity_id`. Repeat for every light.
6. **Add Window Marker** for each window opening (optional in MVP, but author them anyway for future use).
7. **Add Room** per room (optional in MVP, future use).
8. **Add View Preset**: orbit the viewport to a nice angle for "default" view → click → name it `default`. Repeat for `living_room`, `kitchen`, `bedroom`, etc. (3–5 presets recommended).
9. **Validate Model**: all checks should pass green. Fix anything red.
10. **Export for HA-3D**: pick output path, click. A `.glb` is written.

## Add-on file structure

```
blender-addon/
├── __init__.py                # bl_info, register/unregister
├── panels/
│   ├── __init__.py
│   ├── main_panel.py          # N-panel "HA-3D" tab
│   └── property_panel.py      # marker userData editor
├── operators/
│   ├── __init__.py
│   ├── add_light.py
│   ├── add_window.py
│   ├── add_room.py
│   ├── add_view.py
│   ├── set_north.py
│   ├── mark_ceiling.py
│   ├── validate.py
│   └── export.py
├── properties/
│   └── __init__.py            # PropertyGroup definitions
├── utils/
│   ├── __init__.py
│   ├── conventions.py         # constants (prefixes, defaults)
│   └── userdata.py            # Custom Property helpers
└── README.md
```

## Wave 2 features (not in MVP)

- HA REST connection: enter HA URL + long-lived token; the add-on fetches `/api/states` and provides entity_id autocomplete in the Add Light Marker modal.
- Auto-place windows: parse a PDF plan and place `window.*` markers automatically.
- Generate Mebloplan: insert simple block-shaped furniture from a list.
- Visual preview light: render a Blender pointlight at the marker position so the modeler sees the lit scene in Blender's preview.

## Out of scope

- Full Blender MCP integration (Claude steers the add-on). Keep that integration at the MCP layer, not inside the add-on. The add-on is a manual tool.
- Lightmap baking. Sprint scope is real-time only.
- USD/FBX export. glTF only.
