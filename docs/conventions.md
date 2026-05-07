# GLB Marker Conventions

Canonical specification of how a `.glb` model authored for `ha-realtime-3d` must be structured. Both the Blender add-on and the frontend treat this document as the source of truth.

## Coordinate system

- glTF default: **+Y up, -Z forward, right-handed**. Blender's glTF exporter converts from Blender's Z-up to glTF's Y-up automatically.
- Units: **meters**. Blender's default 1 BU = 1 m. The frontend assumes the model is in meters; an apartment's diagonal AABB should be 8–25 m (validator flags out-of-range).
- Origin: anywhere in or near the model. The frontend frames the camera based on the model's AABB, not on absolute coordinates.

## Marker types

All markers except ceilings are **Empty** objects in Blender. Empties carry no geometry; their position, rotation, and `userData` (Blender Custom Properties) are what matters.

### `light.<entity_id>` — HA light placeholder

| Property | Type | Default | Description |
|---|---|---|---|
| **name** | string | required | `light.<entity_id>`, e.g. `light.kitchen_ceiling`. Frontend auto-maps to `hass.states[entity_id]`. |
| `userData.entity` | string | `marker.name` | Override if the marker name differs from the actual entity_id. |
| `userData.type` | `"point"` \| `"spot"` \| `"area"` | `"point"` | Determines which Three.js light type is instantiated. |
| `userData.intensity` | number | `100` | Base light intensity. Multiplied by `brightness/255` from HA. |
| `userData.distance` | number | `8` | Light attenuation range in meters. |
| `userData.angle` | number (radians) | `Math.PI / 4` | For `spot` only: half-angle. |
| `userData.castShadow` | boolean | `false` | Opt-in. **Each enabled point light = 6 cubemap renders.** Use sparingly. |

**Position**: where the bulb is in 3D space.
**Rotation**: relevant for `spot` type — light direction is local `-Z` (Blender Empty's "forward" arrow when displayed as Plain Axes / Single Arrow points along local Z).

Empty display type recommendation: `Sphere` for point lights, `Single Arrow` for spot lights — for visual clarity in Blender.

### `window.<id>` — window opening marker

Reserved for future use (skylight detection, post-effect shafts of light, "windows by which the sun is currently entering" badges). Not consumed by the frontend in MVP, but **author them anyway** — they document the opening positions and let future versions use them without re-exporting.

| Property | Type | Default | Description |
|---|---|---|---|
| **name** | string | required | `window.<id>`, e.g. `window.kitchen_north`. |
| `userData.skylight` | boolean | `false` | If true, this is a roof opening (no ceiling above). |
| `userData.width` | number | optional | Width in meters. |
| `userData.height` | number | optional | Height in meters. |

**Position**: center of the opening.
**Rotation**: window normal points along local `+Y` (outward).

### `room.<id>` — room anchor

Reserved for future per-room features (sensor overlays, room-by-room presets, hover labels).

| Property | Type | Description |
|---|---|---|
| **name** | string | `room.<id>`, e.g. `room.kitchen`, `room.bedroom_main`. |
| `userData.label` | string | Optional human-readable name (e.g. `"Kitchen"`). Defaults to `id`. |
| `userData.area_m2` | number | Optional. |

**Position**: a representative point inside the room (e.g. centroid).

### `view.<id>` — camera preset

| Property | Type | Default | Description |
|---|---|---|---|
| **name** | string | required | `view.<id>`, e.g. `view.default`, `view.living_room`. |
| `userData.label` | string | `id` | Display name in the preset pill. |
| `userData.fov` | number (degrees) | `50` | Field of view. |
| `userData.order` | number | undefined | Sort order in the UI. |

**Position**: camera position.
**Rotation**: camera looks along local `-Z` (Blender camera convention). The Blender add-on can capture this from the current viewport.

The first preset (sorted by `order`, then by name) is the default view shown when the panel opens.

### `compass.north` — geographic north reference

Exactly **one** of these per model.

| Property | Type | Description |
|---|---|---|
| **name** | string | `compass.north` (literal). |

**Position**: irrelevant.
**Rotation**: the empty's local `+Y` axis points toward geographic north in the model's coordinate system.

The frontend computes `northOffset` by reading the world-space rotation of this empty and projecting `+Y` onto the horizontal plane.

### `ceiling.*` — shadow-only mesh

The only marker type that is a **Mesh**, not an Empty.

| Property | Type | Description |
|---|---|---|
| **name** | string | Starts with `ceiling.`, e.g. `ceiling.kitchen`. |
| `userData.shadowOnly` | boolean | Alternative to the name prefix. Set to `true` to flag any mesh as shadow-only. |

On load, the frontend:
1. Replaces the material with `THREE.ShadowMaterial({ opacity: 0 })`.
2. Sets `castShadow = true`, `receiveShadow = false`.

Result: the mesh is invisible to the camera but blocks sun rays in the shadow pass. This is how we keep ceilings out of view without per-camera cutaway logic.

**Modeling guidance:**
- One ceiling mesh per room is fine; a single global ceiling is also fine.
- For atriums / open-plan voids: simply don't model a ceiling there; the sun naturally enters.
- For skylights: cut a hole in the ceiling mesh where the skylight is.
- For sloped roofs (attic, mansard): model the slope as the ceiling — the shadow material respects the geometry.

## Auto-mapping rule

The frontend auto-maps `light.*` markers to HA entities by **exact name match**:

```
marker.name === entity_id
e.g.  marker named "light.kitchen_ceiling"  →  hass.states["light.kitchen_ceiling"]
```

Because the company controls both the HA entity_id namespace (during installation) and the GLB markers (during modeling), this is deterministic in practice. No fuzzy matching, no UI mapping.

**Override** is available via `configuration.yaml`:

```yaml
panel_custom:
  - name: ha-3d
    config:
      model: /local/ha-3d/models/myhome.glb
      mapping:
        light.kitchen_ceiling: light.kitchen_main_pendant
```

Marker `userData.entity` (set in Blender) takes precedence over the name. Use this when you want a more readable marker name in Blender than the actual entity_id.

## Naming reference

| Pattern | Example | Notes |
|---|---|---|
| `light.<word>` | `light.kitchen_ceiling` | snake_case after the dot |
| `light.<word>.<word>` | `light.bedroom.nightstand_left` | nested entity_ids supported |
| `window.<word>` | `window.living_south` | |
| `room.<word>` | `room.bathroom_main` | |
| `view.<word>` | `view.default`, `view.kitchen` | |
| `compass.north` | (literal) | exactly one |
| `ceiling.<word>` | `ceiling.kitchen` | mesh, not empty |

Names are **case-sensitive**. Avoid spaces and special characters.

## Validation checklist

Before exporting, the Blender add-on (`HA-3D Tools → Validate Model`) checks:

- [ ] Exactly one `compass.north` exists.
- [ ] Every `light.*` marker has either `userData.entity` or a name matching the `light.\w+` pattern.
- [ ] Every `light.*` `userData.type` is one of `"point"`, `"spot"`, `"area"` (or absent → defaults to point).
- [ ] At least one `view.*` exists (so the panel has a default camera).
- [ ] No mesh has `userData.shadowOnly === true` AND a non-`ceiling.*` name (probable mistake — pick one convention).
- [ ] AABB diagonal between 5 m and 50 m (catches scale errors — Blender → glTF unit mismatches are surprisingly common).
- [ ] No texture > 4096 px (catches accidental ultra-high-res maps).
- [ ] File size < 50 MB after DRACO compression.
