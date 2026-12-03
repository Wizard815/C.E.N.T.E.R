# Mods and plugins

_As of 2026-12-03._ Several systems grow by plug-ins instead of new apps.

## D.A.S.H mods

"DASH is the app": one DASH phone app carries every mod, and pushes config (or
new firmware, when a mod needs device code) to the ESP32. Mods speak
**dash-mod v1**: one JSON object of at most 240 bytes with `m` (mod id), `t`
(type), `s` (sequence) and optional `ts`. Transports: MQTT
`dash/v1/<mod>/<t>` (retained), ESP-NOW (channel 6, shared key) or UART lines.
Spec: `docs/mods/` on the mods branch.

> **Not on `main` yet.** The mod system lives in stacked, open PRs:
> [#1](https://github.com/Wizard815/D.A.S.H/pull/1) (FAITH projects screen) →
> [#2](https://github.com/Wizard815/D.A.S.H/pull/2) (mods, Files, bridge) →
> [#4](https://github.com/Wizard815/D.A.S.H/pull/4) (offline truck brain).
> Read the docs on [the #2 branch](https://github.com/Wizard815/D.A.S.H/tree/claude/project-thread-cysk63/docs).

| Mod | What it shows or does | Talks to |
|---|---|---|
| **Atlas** | truck status, OBD2 and codes, sync, weather, power, GPS, fob and remote start, Truck Share QR | truckd via Lil_Guy (frames) or HTTP (owner actions) |
| **Power** | truck / house battery / reserve, emergency mode | Atlas |
| **Lights** | 8 relay channels, light bar locked above 25 mph | Atlas |
| **Cams** | trail and rock cams | Atlas (owner token) |
| **Mesh** | Meshtastic nodes on an SD tile map | Atlas |
| **Water** | water tank level and temp (load-cell scale) | Atlas |
| **Brain** | "Ask the truck" over BLE | Atlas → home Argos, phone, or cloud |
| **FAITH** | health, Projects (read-only), Yes/No for held actions | FAITH |
| **TITAN** | glance of services | T.I.T.A.N `/api/glance` ([T.I.T.A.N PR #1](https://github.com/Wizard815/T.I.T.A.N/pull/1), open) |
| **HA** | chosen Home Assistant entities and alerts | Home Assistant (toggles off by default) |
| **Files** (built in) | SD card share with QR; syncs to Truck Share | DASH's own Wi-Fi |

Not on hardware yet; the firmware and app have been built and tested in
software only.

## A.T.L.A.S mods

The truck's own add-ons live in
[A.T.L.A.S docs/mods.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/mods.md):
cooler sensors, sentry and camp cams, lights, house power, water, mesh map,
camp page for guests, music (mpd), offline maps, and S.C.R.E.E.N.

## Hermes plugins and skills

- **Hermes Agent plugins** come from the fork's `plugin-catalog/` (SHA-pinned
  and scanned). Studio auto-installs `homeassistant`, `langfuse`,
  `agent-importers`, `mcp-serve`, `bubblewrap`, `rea`, `print3d` and
  `gadget` (the D.A.S.H link). `homeassistant` and `langfuse` do nothing until
  their keys are set.
- **Homelab skills** (Studio `packages/homelab-skills`): look-before-build,
  repo-pack, to-markdown, code-map, the caveman family, `immich`, `forgejo`.
- **Studio tools:** MCP directory, "Add a repo" (repomix), markitdown on
  upload, the browser panel the chat model drives, sandboxes, chats that
  message each other, Projects with threads.
- Ask Wizard before installing third-party Hermes plugins.

## Alexandria house rules

Alexandria's house rules are mods per world (inspiration rerolls, spell
points, MANA, DownTime, initiative crits, or your own). See
[Alexandria docs/MODS.md](https://github.com/Wizard815/alexandria/blob/main/docs/MODS.md).

## Other plug-in points

- **A.U.T.O plugins:** `plugins.d` scripts on a machine add metrics and
  problems (amdgpu, zfs, ups, Windows Update). Refused if others can write them.
- **T.I.T.A.N skills:** Markdown playbooks the helper reads, filtered by role.
- **Orb widgets:** apps YAML (sonarr, radarr, tautulli, seerr, immich and more).
- **Unmanic plugins:** in [Arbiter](../systems/arbiter.md).
