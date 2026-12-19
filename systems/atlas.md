# A.T.L.A.S

**Adventure Tech: Link, Archive, Sync.** A small homelab that lives in the
truck. The Pi sleeps fully off while parked, wakes to look for home, and syncs
the trip home: records into Overseer, files to Unraid, live state into Home
Assistant. While driving or in Share mode it runs the truck's Wi-Fi, a guest
photo share, GPS, weather and OBD2. Atlas is also a DASH mod.

- **Repo:** [Wizard815/A.T.L.A.S](https://github.com/Wizard815/A.T.L.A.S) (Go for `truckd`)
- **Hardware:** Big_Mama (Pi 3B+), Lil_Guy (Seeed XIAO ESP32C6 bridge, the only always-on chip; chosen 2026-12-03), The_Juice (LTO reserve battery), USB 4G modem, two Wi-Fi radios, SSD
- **Status:** designed, parts of `truckd` written, nothing run on the truck, as of 2026-12-19

## What it does

- **Uplinks:** home Wi-Fi > wired > other Wi-Fi > Starlink > LTE > phone >
  mesh, with data caps per link.
- **Truck Share:** copyparty file share on port 3923; DASH syncs into it.
- **Remote start:** the fob is wired to Lil_Guy; BLE start with a signed key.
- **Power:** low-battery shutdown at 15%; emergency mode duty-cycles down to
  3%.
- **Mods:** cams, lights, house power, water, mesh map, camp page, music,
  offline maps. See [mods](../docs/mods.md#atlas-mods).
- **Dashboard** at `atlas.local`: Status, 4G, Wi-Fi, Power, Links, Mods,
  Brain.
- **Ask the truck:** home Argos first, then the phone's offline model, then
  cloud (off by default). The Pi runs no model.
- **Editions:** Atlas Lite (one Pi) and Atlas-PAC (backpack).
- **Agents (MCP):** `POST /mcp` lets any MCP client use the truck. Read
  tokens only read. Changing tools need an owner token and `confirm`. Start
  is refused while moving or when speed is unknown. Mechanic mode lets agents
  only lock and turn things off. Every call is logged and synced to Overseer.
  Runs in the demo; not yet wired into truckd's `main`.

## Talks to

| Who | Why | How |
|---|---|---|
| [D.A.S.H](dash.md), [S.C.R.E.E.N](screen.md), phone app | show and control the truck | dash-mod v1 frames, BLE, truckd HTTP |
| [Overseer](overseer.md) | trip records, agent action log (`kind: truck_agent`) | sync when home |
| [FAITH](faith.md), [Hermes](hermes.md), phone brain | use the truck as tools | MCP at `/mcp`, read or owner token ([docs/agents.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/agents.md)) |
| Unraid | files | sync when home |
| Home Assistant | live state | MQTT discovery |
| [Argos](argos.md) | answers | over home link or LTE |
| Mattermost | alerts to `~truck`, the owner asks the truck in a DM | `atlas` bot, REST posts, token in env ([docs/mattermost.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/mattermost.md)) |
| Forgejo | updates for the Pi program (and Lil_Guy firmware, not built yet) | latest release, signed `SHA256SUMS` (ed25519 update key), parked on home Wi-Fi or a cable only ([docs/updates.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/updates.md)) |

## Where to read more

[docs/start-here.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/start-here.md),
[docs/system-map.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/system-map.md),
[docs/api.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/api.md),
[docs/agents.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/agents.md),
[docs/power.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/power.md),
[docs/editions.md](https://github.com/Wizard815/A.T.L.A.S/blob/main/docs/editions.md)
