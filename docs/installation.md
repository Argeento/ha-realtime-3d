# Installation

How `ha-realtime-3d` is deployed to a client's Home Assistant.

## Audience

This document is written for the company staff installing `ha-realtime-3d` at a client site. The client is assumed to have:

- A working Home Assistant installation (any flavor: OS, Supervised, Container, Core).
- SSH access enabled (Add-on "Advanced SSH & Web Terminal" or a host-level SSH for Container/Core).
- A pre-built `.glb` model (created with the Blender add-on, see [blender-addon.md](blender-addon.md)).
- All `light.*` entities configured in HA, with `entity_id`s matching the marker names in the GLB.

## Prerequisites checklist

Before running the installer:

- [ ] HA running and reachable.
- [ ] SSH access works: `ssh root@klient-ha.local` (or whatever the host is).
- [ ] Local copy of the client's `.glb` on your laptop.
- [ ] Geographic north offset known (degrees, clockwise from "model's local +Y").
- [ ] HA `latitude`/`longitude` set in `Configuration → System → General → Location`.

## One-liner installation

```bash
# From your laptop, transfer the model to the client's HA
scp ~/clients/client42/model.glb root@klient42-ha:/tmp/

# SSH in and run the installer
ssh root@klient42-ha "curl -sSL https://raw.githubusercontent.com/<owner>/ha-realtime-3d/main/scripts/install.sh \
  | bash -s -- \
      --client client42 \
      --model /tmp/model.glb \
      --north 47"
```

Or as a single command from your laptop:

```bash
scp ~/clients/client42/model.glb root@klient42-ha:/tmp/ && \
ssh root@klient42-ha "curl -sSL https://raw.githubusercontent.com/<owner>/ha-realtime-3d/main/scripts/install.sh \
  | bash -s -- --client client42 --model /tmp/model.glb --north 47"
```

## What the installer does

```
1. Detect HA installation type
   ├─ /config/configuration.yaml exists?           → OS / Supervised (via SSH addon)
   ├─ ~/.homeassistant/configuration.yaml exists?  → Core
   └─ Docker container with /config bind-mount?    → Container

2. Download frontend bundle
   └─ from GitHub Release for --version (default: latest)
   └─ extract to <config>/www/ha-3d/

3. Copy model
   └─ mv <--model path> <config>/www/ha-3d/models/<--client>.glb

4. Write panel config
   └─ <config>/ha-3d.yaml:
        - name: ha-3d
          sidebar_title: 3D View
          sidebar_icon: mdi:home-floor-1
          module_url: /local/ha-3d/ha-3d-panel.js
          config:
            model: /local/ha-3d/models/<--client>.glb
            north_offset_deg: <--north>

5. Patch configuration.yaml (idempotent)
   └─ append "panel_custom: !include ha-3d.yaml" if not already present

6. Validate config
   └─ hass --script check_config (or container equivalent)

7. Restart HA
   └─ unless --no-restart was passed

8. Print instructions
   └─ "Open dashboard, sidebar → 🏠 3D View"
```

## Installer flags

| Flag | Required | Default | Description |
|---|---|---|---|
| `--client <name>` | yes | — | Identifier for this installation. Used as the model filename and config key. |
| `--model <path>` | yes | — | Local path on the HA host to the `.glb` file. SCP it there first. |
| `--north <degrees>` | no | `0` | North offset in degrees. Used as fallback if the GLB has no `compass.north` marker. |
| `--version <tag>` | no | `latest` | GitHub Release tag to install. |
| `--no-restart` | no | false | Skip HA restart at the end. You'll need to restart manually. |
| `--update-only` | no | false | Update the frontend bundle only; keep the existing model. |
| `--reinstall` | no | false | Wipe `<config>/www/ha-3d/` and `<config>/ha-3d.yaml` first. |
| `--dry-run` | no | false | Show what would happen without making any changes. |

## Update flow

When you've improved the model in Blender and want to ship the new version:

```bash
# Locally: re-export from Blender via "Export for HA-3D"
# Then:
scp ~/clients/client42/model.glb root@klient42-ha:/tmp/
ssh root@klient42-ha "curl -sSL .../install.sh | bash -s -- --client client42 --model /tmp/model.glb"
```

The installer is idempotent — re-running with the same `--client` updates files in place without duplicating config entries.

To update only the frontend code (e.g. after a `ha-realtime-3d` release):

```bash
ssh root@klient42-ha "curl -sSL .../install.sh | bash -s -- --client client42 --update-only"
```

## Uninstall

```bash
ssh root@klient42-ha "curl -sSL https://raw.githubusercontent.com/<owner>/ha-realtime-3d/main/scripts/uninstall.sh | bash"
```

This removes:
- `<config>/www/ha-3d/` (entire folder)
- `<config>/ha-3d.yaml`
- The `panel_custom: !include ha-3d.yaml` line in `configuration.yaml`

It does **not** remove anything from the client's HA entities or HA configuration outside of those.

## Manual installation (when curl|bash isn't an option)

Some setups (Core install on a locked-down host, no internet on HA) require manual steps:

1. Download the release zip on your laptop: `ha-realtime-3d-v1.2.0.zip` from GitHub Releases.
2. SCP it: `scp ha-realtime-3d-v1.2.0.zip root@klient42-ha:/tmp/`.
3. SSH in and:

```bash
ssh root@klient42-ha
mkdir -p /config/www/ha-3d
cd /config/www/ha-3d
unzip /tmp/ha-realtime-3d-v1.2.0.zip
mkdir -p models
mv /tmp/model.glb models/client42.glb

cat > /config/ha-3d.yaml <<'EOF'
- name: ha-3d
  sidebar_title: 3D View
  sidebar_icon: mdi:home-floor-1
  module_url: /local/ha-3d/ha-3d-panel.js
  config:
    model: /local/ha-3d/models/client42.glb
    north_offset_deg: 47
EOF

# Then edit /config/configuration.yaml — add at the end:
#   panel_custom: !include ha-3d.yaml

# Validate and restart
hass --script check_config
ha core restart  # OS/Supervised
# or: docker restart homeassistant   (Container)
# or: systemctl restart home-assistant@homeassistant  (Core via systemd)
```

## Troubleshooting

### Panel doesn't appear in sidebar after restart

- Check `configuration.yaml` has `panel_custom: !include ha-3d.yaml`.
- Check the file `<config>/ha-3d.yaml` exists and is valid YAML.
- Check `<config>/www/ha-3d/ha-3d-panel.js` exists.
- Hard-refresh browser (Ctrl+Shift+R) to clear HA frontend cache.
- Check HA logs: `ha core logs` or `docker logs homeassistant`. Look for errors mentioning `panel_custom` or `ha-3d`.

### Panel loads but model is missing or black

- Open browser DevTools → Network tab → reload panel.
- Find the `.glb` request. Status?
  - `404` → the model path is wrong. Check `config.model` in `<config>/ha-3d.yaml`. Verify file exists at `<config>/www/ha-3d/models/<client>.glb`.
  - `200` but tiny size → SCP transferred a partial file. Re-SCP.
- DevTools → Console: any errors mentioning `useGLTF` or `THREE`?

### Sun is in the wrong place

- Verify `latitude` and `longitude` in HA's `Configuration → System → General → Location`.
- Verify the model has a `compass.north` marker, OR the panel config has `north_offset_deg`.
- Open the panel; check console for the warning "Sun azimuth divergence > 5°" — if logged, your north offset is wrong by ~that amount.

### Lights in HA toggle but the 3D scene doesn't update

- DevTools → Console: errors during WebSocket subscribe?
- Check that the marker `name` matches the entity_id exactly (case-sensitive).
- The `<UnmappedMarkers>` debug panel (toggle in UI) lists markers with no matching entity.

### Performance is poor on a tablet

- The panel auto-detects GPU tier via `usePerformanceMonitor`. If it's stuck on `high`, hard-refresh.
- Check tier in DevTools → Console (logged on first frame).
- Manually pin tier via the panel config: `config.quality_tier: low | mid | high`.

## Network requirements

After installation, the panel runs entirely client-side and **does not phone home or use any external services**. All assets (frontend bundle, GLB) are served by the local HA. No telemetry. No cloud calls.

Only the **installer** itself needs internet access — to download the frontend bundle from GitHub Releases. After installation, the client can be fully air-gapped.

For air-gapped clients: use the manual installation flow with a pre-downloaded zip.
