# Architecture

High-level overview of how `ha-realtime-3d` is wired together. This is the canonical "how it fits" doc — read it after [CLAUDE.md](../CLAUDE.md) and before writing code.

## The three artifacts

`ha-realtime-3d` produces three deliverables:

1. **Frontend bundle** (`frontend/dist/ha-3d-panel.js` after Vite build) — the panel that renders in the client's HA.
2. **Blender add-on** (`blender-addon/`, packaged as `.zip`) — installed in the company's Blender, used to author models.
3. **Installer script** (`scripts/install.sh`) — run on the client's HA via SSH; deploys frontend bundle + model + panel registration.

They live in one monorepo because they share marker conventions and are versioned together.

## Runtime data flow

```
┌─────────────────────────── Home Assistant server ──────────────────────────┐
│                                                                            │
│  configuration.yaml                                                        │
│    panel_custom: !include ha-3d.yaml                                       │
│                                                                            │
│  /config/www/ha-3d/                                                        │
│    ├── ha-3d-panel.js   ← frontend bundle (served as /local/ha-3d/)        │
│    └── models/<client>.glb                                                 │
│                                                                            │
│  HA frontend serves the SPA, instantiates <ha-3d-panel> as panel route     │
│                                                                            │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │ hass setter
                                      ▼
┌─────────────────────────── Browser (panel iframe-route) ──────────────────┐
│                                                                            │
│  class Ha3DPanel extends HTMLElement {                                     │
│    set hass(h) { bus.dispatchEvent(new CustomEvent('hass-update', h)) }    │
│    connectedCallback() { ReactDOM.createRoot(this).render(<App>) }         │
│  }                                                                         │
│                                                                            │
│  <App>                                                                     │
│    │                                                                       │
│    ├── HassProvider (bus → useSyncExternalStore)                           │
│    │     └── useHaState(entity_id) returns { state, attributes }           │
│    │                                                                       │
│    ├── <Canvas frameloop="demand" shadows="soft">                          │
│    │     ├── <Sky sunPosition={…SunCalc…} />                               │
│    │     ├── <directionalLight castShadow … />     ← sun                  │
│    │     ├── <Apartment glb={modelPath}>                                   │
│    │     │     ├── geometry meshes (walls, floors, furniture)              │
│    │     │     ├── ceiling.* meshes  → ShadowMaterial swap on load         │
│    │     │     └── markers (light.*, window.*, view.*, compass.*)          │
│    │     ├── {haLights.map(l => <HaLight … />)}                            │
│    │     ├── <CameraControls />     ← view presets + free orbit            │
│    │     └── <EffectComposer><N8AO /><Bloom /></EffectComposer>            │
│    │                                                                       │
│    └── DOM overlay UI                                                      │
│          ├── time scrubber (LIVE / PREVIEW)                                │
│          ├── view preset pills                                             │
│          ├── hover tooltip                                                 │
│          └── unmapped markers debug panel                                  │
└────────────────────────────────────────────────────────────────────────────┘
```

## Bridge: HA `hass` object → React

Home Assistant calls `element.hass = newHass` on every state change in the connected HA instance. That happens dozens of times per second on a typical setup.

We handle this with a manual event bus + `useSyncExternalStore` to avoid re-rendering the React tree on every `hass` mutation:

```ts
// Pseudocode
class Ha3DPanel extends HTMLElement {
  private bus = new EventTarget();
  private currentHass: HassObject | null = null;

  set hass(h: HassObject) {
    this.currentHass = h;
    this.bus.dispatchEvent(new CustomEvent('hass-update', { detail: h }));
  }

  connectedCallback() {
    const root = ReactDOM.createRoot(this);
    root.render(<App bus={this.bus} getHass={() => this.currentHass} />);
  }
}
```

Inside React:

```ts
function useHaState(entityId: string) {
  const { bus, getHass } = useHassContext();
  return useSyncExternalStore(
    (callback) => {
      const handler = (e: CustomEvent) => {
        const newState = e.detail.states[entityId];
        if (newState !== lastState[entityId]) callback();
      };
      bus.addEventListener('hass-update', handler);
      return () => bus.removeEventListener('hass-update', handler);
    },
    () => getHass()?.states[entityId] ?? null
  );
}
```

Components subscribe per-entity, not to the whole `hass`. Only components rendering an entity that actually changed re-render. Only when a render produces a visible change does the canvas re-paint (because of `frameloop="demand"` + an `invalidate()` triggered by the state change).

## GLB loading and marker traversal

On model load:

```ts
const gltf = useGLTF(modelPath);

const markers = useMemo(() => {
  const out = { lights: [], windows: [], rooms: [], views: [], compass: null };
  gltf.scene.traverse((obj) => {
    if (obj.name.startsWith('light.')) out.lights.push(obj);
    else if (obj.name.startsWith('window.')) out.windows.push(obj);
    else if (obj.name.startsWith('room.')) out.rooms.push(obj);
    else if (obj.name.startsWith('view.')) out.views.push(obj);
    else if (obj.name === 'compass.north') out.compass = obj;
    else if (obj.isMesh && (obj.name.startsWith('ceiling.') || obj.userData.shadowOnly)) {
      obj.material = new THREE.ShadowMaterial({ opacity: 0 });
      obj.castShadow = true;
      obj.receiveShadow = false;
    }
  });
  return out;
}, [gltf]);
```

See [conventions.md](conventions.md) for the full marker spec.

## Sun position pipeline

```
hass.config.latitude, hass.config.longitude   ─┐
                                               ├──▶ SunCalc.getPosition() ──▶ {azimuth, altitude}
datetime (LIVE: now() | PREVIEW: scrubber)    ─┘                                       │
                                                                                       │
markers.compass.north (or config.north_offset_deg fallback)                            │
                              │                                                        │
                              ▼                                                        │
                       northOffset (radians)  ──────────────────┐                      │
                                                                ▼                      ▼
                                                   adjusted azimuth = azimuth − northOffset
                                                                            │
                                                                            ▼
                                                spherical → vec3 sunPosition (distance ≈ 50)
                                                                            │
                                                                            ▼
                                              <Sky sunPosition={…} />   <directionalLight position={…} />
```

In LIVE mode, sun position recomputes every 60s (sun moves ~0.25°/min). In PREVIEW mode, recomputes only when the scrubber changes.

Sanity check: subscribe to `hass.states['sun.sun'].attributes.azimuth` and warn in console if the difference exceeds 5°. This catches a wrong `compass.north` early.

## HA light rendering pipeline

For each `light.*` marker:

```tsx
function HaLight({ marker }) {
  const entityId = marker.userData.entity ?? marker.name;
  const state = useHaState(entityId);
  if (!state || state.state !== 'on') return null;

  const brightness = (state.attributes.brightness ?? 255) / 255;
  const color = stateToColor(state); // RGB | color_temp → THREE.Color
  const intensity = brightness * (marker.userData.intensity ?? 100);
  const LightComponent = marker.userData.type === 'spot' ? 'spotLight' : 'pointLight';

  return (
    <group position={marker.position} quaternion={marker.quaternion}>
      <LightComponent
        intensity={intensity}
        color={color}
        distance={marker.userData.distance ?? 8}
        decay={2}
        angle={marker.userData.angle}
        castShadow={marker.userData.castShadow ?? false}
      />
      {/* Visible bulb */}
      <mesh>
        <sphereGeometry args={[0.03]} />
        <meshStandardMaterial
          emissive={color}
          emissiveIntensity={brightness * 5}
          color="#ffffff"
        />
      </mesh>
      {/* Click target — invisible, larger */}
      <mesh onClick={() => toggleEntity(entityId)} onPointerEnter={…} onPointerLeave={…}>
        <sphereGeometry args={[0.3]} />
        <meshBasicMaterial transparent opacity={0} />
      </mesh>
    </group>
  );
}
```

`<Bloom>` in the EffectComposer picks up the high-emissive bulbs and produces the glow halo.

## Camera and view presets

```tsx
<CameraControls
  ref={controlsRef}
  makeDefault
  smoothTime={0.5}
/>

// On preset click
controlsRef.current.setLookAt(
  marker.position.x, marker.position.y, marker.position.z,
  target.x, target.y, target.z,
  true // smooth
);
```

View presets come from `view.*` markers in the GLB. Each has a position (the camera position) and a forward axis (the camera target = position + local -Z). Optional `userData.fov`.

## Ceiling occlusion

Ceilings are present in the GLB as regular meshes (named `ceiling.*` or with `userData.shadowOnly === true`). On load, their material is replaced:

```ts
mesh.material = new THREE.ShadowMaterial({ opacity: 0 });
mesh.castShadow = true;
mesh.receiveShadow = false;
```

Result:
- Camera never sees the ceiling (material renders nothing).
- Sun rays passing through the ceiling are blocked (`castShadow=true` works in shadow pass regardless of opacity).

This is why we don't need any auto-cutaway / fade logic. Per-room geometry, atriums, skylights, sloped attic ceilings — all handled naturally by the modeler in Blender.

## Auto quality scaling

```tsx
<Canvas dpr={[1, 2]}>
  <PerformanceMonitor onChange={({ factor }) => setTier(factorToTier(factor))} />
  <Apartment quality={tier} />
</Canvas>
```

| Tier | Shadow map | SSAO | DPR | Bloom |
|---|---|---|---|---|
| low | 512 | off | 1 | off |
| mid | 1024 | low quality | 1.5 | on |
| high | 2048 | high quality | 2 | on |

`usePerformanceMonitor` from drei watches frame rate and downgrades tier if frames drop. User never sees a "settings" dialog — the panel adapts on its own.

## Edge cases (Sprint 7)

The 5 must-handle scenarios:

1. **GLB load fail** → catch in `useGLTF` Suspense boundary, render DOM error overlay with model path and a "Contact your administrator" message.
2. **WebSocket disconnect** → `home-assistant-js-websocket` raises events. Show a semi-transparent "Reconnecting..." overlay; freeze scene at last known state (don't render arbitrary defaults).
3. **No `compass.north` marker AND no `north_offset_deg` in config** → `console.warn`, default to 0°, show a warning badge "⚠ Orientation unset" in the corner.
4. **Marker `light.foo` but no `hass.states['light.foo']`** → render a yellow bulb (vs. green=on, gray=off), tooltip "⚠ Entity not found". Add to `<UnmappedMarkers>` debug list.
5. **WebGL2 unsupported** → detect early, render a DOM message: "Your browser does not support 3D rendering. Please use a desktop browser or update."

## Module boundaries

```
frontend/src/
├── App.tsx                        # top-level: providers, routing
├── panel-shell.ts                 # HTMLElement + ReactDOM bridge
├── ha/
│   ├── HassProvider.tsx           # bus + useSyncExternalStore
│   ├── useHaState.ts              # per-entity subscription
│   └── callService.ts             # toggle/turn_on/turn_off helpers
├── scene/
│   ├── Apartment.tsx              # GLB loader + marker traversal
│   ├── HaLight.tsx                # one entity → emissive bulb + light
│   ├── Sun.tsx                    # SunCalc + Sky + directionalLight
│   ├── Camera.tsx                 # CameraControls + view presets
│   └── effects.tsx                # N8AO + Bloom composition
├── ui/
│   ├── TimeScrubber.tsx           # LIVE/PREVIEW + slider
│   ├── ViewPills.tsx              # camera preset buttons
│   ├── Tooltip.tsx                # DOM hover info
│   └── UnmappedMarkers.tsx        # debug panel
└── conventions/
    └── markers.ts                 # marker name parsing, userData types
```
