# Ports

_As of 2026-12-15._ Default host ports from each repo's compose or docs.
Inside `ai_net`, apps use the container name (`http://argos:8080`). Check the
repo before trusting a row; a few are known clashes.

| Port | App | Notes |
|---|---|---|
| 3000 / 3030 / 222 | Forgejo | 3000 inside Docker, 3030 on the LAN, SSH 222 |
| 3002 | Uptime Kuma | |
| 3015 | SwarmVault viewer (wiki graph trial) | bound to the LAN IP |
| 3033 | Overseer's Grafana | profile `grafana` |
| 3923 | Truck Share (copyparty) on Atlas | in the truck |
| 5140 (UDP and TCP) | A.U.T.O hub syslog | Sophos firewall logs; only from listed addresses; off unless `AUTO_SYSLOG_ADDR` is set |
| 8080 | Atlas truckd API and `/mcp` | in the truck; also over WireGuard |
| 4321, 8383 | milaclone-mcp board, its MCP | |
| 5000 | fan-bridge | |
| 5001 | UpstreamManager | where Studio's Upstream tab looks |
| 6060 | Hermes Studio (Unraid container) | |
| 7681 | Orb's btop page (optional) | keep it on the LAN IP |
| 8000 | mx-llama.cpp server | clashed with the old Omi backend's default |
| 8070 | B.M.O | dashboard, API, `/mcp` |
| 8080 / 8081 | Argos | 8080 inside `ai_net`, 8081 on the LAN (confirm on the box) |
| 8082 | Argos Builder | |
| 8085, 8790, 8181 | Omi (old omi-local fork) services | bound to 127.0.0.1 by default; go away when the new Omi takes over |
| 8089 | argos-node (second PC) | model traffic only |
| 8090 | ALLGlance gateway | **clashes** with Alexandria's internal 8090 |
| 8091 | ALLGlance WebDAV | **clashes** with Odysseus's ntfy |
| 8095 | Pondering Orb | |
| 8097 | F.A.I.T.H | |
| 8099 | Overseer | |
| 8110 | Mealie | |
| 8111 | Homebox | |
| 8125 | Omi (new code) | page, phone API, `/mcp`; one container |
| 8130 | T.I.T.A.N | titan-hands is on a private network |
| 8140 | A.U.T.O hub | |
| 8150 | DASH gateway | behind the reverse proxy with HTTPS |
| 8185 | getmytools (planned) | page, `/api`, `/mcp` |
| 8188 | ComfyUI (pictures and 3D, behind Argos) | `comfyui` on `ai_net` |
| 8170 | Radio Tower | page, API, `/mcp`, `/hooks/titan` |
| 8175 | Workshop | page, `/api`, `/mcp`, `/v1` run gateway; runners call back on `/job/` |
| 8190 | Coinpile | |
| 8196 | argos-train (LoRA training, behind Argos) | `argos-train` on `ai_net`, no LAN port |
| 8407 | Immich | |
| 8642, 8648 | Hermes API, Hermes Studio (Hermes box) | |
| 8765 | Hermes gadget WebSocket (for D.A.S.H) | `/gadget`. Also the default for mcp-kanka: don't run both on one host |
| 8888 | Unmanic | Arbiter plugins upload here |
| 9700–9799 | labs | stand-ins only |
| 9740 | L.A.B (Live Argos Board, container `benchboard`) | the one labs app deployed on Unraid; page, `/tv`, `/workshop` |
| 9940 | A.U.T.O demo | `go run ./demo` |
| 9941 | Radio Tower demo | `go run ./demo` |
| 9989 | legendkeepermcp | unconfirmed |

Free-port rule of thumb: pick something not listed here, add it here in the
same commit.
