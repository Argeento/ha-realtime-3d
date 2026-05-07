# Contributing

Thanks for the interest. This project is a hybrid: an internal tool for an HA integration company, published openly under MIT for the broader Home Assistant community.

## Issues

Bug reports and feature suggestions are welcome. Please include:

- HA version and installation type (OS / Container / Supervised / Core).
- Browser and device.
- For visual issues: a screenshot or short video.
- For loading issues: the browser DevTools console log.

## Pull requests

For typo fixes and obvious bugs: open a PR.

For anything else (new features, refactors, dependency changes): **open a discussion or issue first.** This project has a frozen scope and roadmap (see [README](README.md) and [docs/development.md](docs/development.md)). PRs that expand scope without prior agreement will be politely declined regardless of code quality.

### Locked-in technical decisions

These decisions came out of design sessions and are not up for re-debate without strong new evidence:

- React + R3F + drei + Vite + TypeScript stack.
- `panel_custom` (not HACS, not Add-on, not iframe).
- Real-time PBR rendering with N8AO + Bloom (no baked lightmaps).
- `ShadowMaterial({opacity:0})` for ceilings (no cutaway/fade logic).
- SunCalc for sun position (not `hass.states['sun.sun']` — except as sanity check).
- Auto-mapping `marker.name === entity_id`.
- `frameloop="demand"` always.

### Out of permanently scope

If you want any of these, please fork — they will not be merged here:

- Full FPS walking mode.
- Volumetric god rays.
- Baked lightmaps / lightmap UVs.
- AR view (WebXR).
- In-panel light position editor.
- HACS distribution.

## Code style

- Frontend: standard React + TypeScript. Prettier defaults. ESLint with React + a11y rules.
- Blender add-on: PEP 8. Type hints where Blender API allows.
- Commit messages: imperative mood, one-line subject, optional body. Reference issues with `#NN`.

## Local development

See [docs/development.md](docs/development.md) for setup instructions and sprint context.
