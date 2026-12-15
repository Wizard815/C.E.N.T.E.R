# Home apps

Off-the-shelf apps on Unraid that Wizard's own apps connect to. They have no
repo of Wizard's.

Sign-in: apps marked **(Authentik)** have a "Sign in with Authentik" button and
keep a local admin login as break-glass. Admin tools without their own login sit
behind the Authentik gate at the reverse proxy. See [Authentik](authentik.md).

| App | Port | What it's for | Who uses it |
|---|---|---|---|
| **[Home Assistant](home-assistant.md)** | 8123 | the house: lights, locks, sensors, voice, homelab dashboards | FAITH (hands), D.A.S.H HA mod, A.T.L.A.S (MQTT), Overseer (history) |
| **Immich** (Authentik) | 8407 | family photos | FAITH (per-person keys), Orb widget, Overseer (counts only), Studio skill |
| **Homebox** (Authentik) | 8111 | house inventory | FAITH inventory tools; private tag hides items from kids |
| **Mealie** (Authentik) | 8110 | recipes | |
| **Uptime Kuma** | 3002 | uptime | T.I.T.A.N, Orb |
| **ntfy** | | push alerts | FAITH, Orb, T.I.T.A.N |
| **Mattermost** (Authentik) | | the chat hub for the whole AI stack, and family chat | FAITH's bot (personal, family, parents chats); Atlas's `atlas` bot (`~truck` alerts, owner DM); Radio Tower's `radio` bot (one private channel per room, only Wizard); new chatting apps join as their own bot |
| **Plex, Sonarr, Radarr, Prowlarr, SABnzbd, Bazarr, Tautulli, Seerr** | | the media stack | Orb widgets, T.I.T.A.N cards; anime gets dual audio via separate `*-dub` instances |
| **Audiobookshelf** (Authentik) | | audiobooks | the family; Authentik users are made on first sign-in |
| **Unmanic** | 8888 | media transcoding | [Arbiter](arbiter.md) plugins |
| **AMP** | | game servers (Enshrouded) | T.I.T.A.N starts or restarts single games |
| **Firefly III** | | money | [Money](money.md) |
| **Forgejo** (Authentik) | 3030 | private Git | [Forge](forge.md) |
| **Grafana** (Authentik) | 3033 | charts on Overseer data; its own name behind the reverse proxy | Authentik `admin` → Admin, `parent` → Viewer |

_As of 2026-12-14._ Ports are Unraid host ports; blank means not recorded
here yet.
