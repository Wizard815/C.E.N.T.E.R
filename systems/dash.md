# D.A.S.H

**Direct Agent System Hub.** A pocket ESP32 touchscreen that talks to the
whole agent stack: hold a button, speak, and the answer, approvals and your
day show up on a small screen. Plus one DASH phone app. Formerly PocketAgent.

- **Repo:** [Wizard815/D.A.S.H](https://github.com/Wizard815/D.A.S.H)
- **Hardware:** Freenove ESP32 4.0" display board (WROOM-32E, 320x480), knob and buttons on an MCP23017, SD card, Li-ion cell
- **Status:** firmware and Android app built in open stacked PRs (#1 → #2 → #4), nothing flashed or run on a phone yet, as of 2026-12-06

## What it does

- **"DASH is the app":** one phone app carries every mod and pushes config
  (or firmware) to the device. The FAITH app stays separate.
- **Mods** for Atlas (the truck), FAITH, T.I.T.A.N, Home Assistant, plus the
  truck add-ons (power, lights, cams, mesh, water, brain). See
  [mods](../docs/mods.md#dash-mods).
- **Files:** a built-in SD share with its own Wi-Fi and QR code; syncs to
  the truck's better share.
- **BLE live reports** to the phone.
- **Offline truck brain:** the phone app can run a small model in Termux
  when there's no home link.

## Talks to

| Who | Why | How |
|---|---|---|
| Hermes Agent | voice chat, cards, approvals | `hermes-gadget.v1` WebSocket, 8765 |
| [F.A.I.T.H](faith.md) | family view, Yes/No, projects | paired like a wall screen; separate phone and device tokens |
| [T.I.T.A.N](titan.md) | service glance | read-only token |
| [Orb](orb.md), Home Assistant | today, tasks; chosen entities | tokens |
| [A.T.L.A.S](atlas.md) | everything truck | dash-mod v1 frames via Lil_Guy (ESP-NOW), truckd HTTP for owner actions |
| Omi | truck brain's `omi_search` | Omi mod: `POST /v1/dev/user/ask`, read-only `omi_dev_` key |
| DASH gateway, optional ([`gateway/`](https://github.com/Wizard815/D.A.S.H/tree/main/gateway), port 8150) | fallback away from home: truckd, T.I.T.A.N glance, Omi and FAITH asks, MQTT reports | HTTPS, one gateway token from the phone; the gateway holds its own truckd, T.I.T.A.N, Omi (`omi_dev_`, read only) and FAITH (`fapp_`) tokens. Built, not deployed |

## Rules that matter

- DASH runs no model; it uses whatever Hermes or FAITH use.
- Every connector is optional with its own switch.
- Owner actions (remote start, pairing) use truckd HTTP and the owner token,
  never broadcast frames.

## Where to read more

[docs/architecture.md](https://github.com/Wizard815/D.A.S.H/blob/main/docs/architecture.md),
[docs/integrations.md](https://github.com/Wizard815/D.A.S.H/blob/main/docs/integrations.md),
mods docs on the [PR #2 branch](https://github.com/Wizard815/D.A.S.H/tree/claude/project-thread-cysk63/docs)
