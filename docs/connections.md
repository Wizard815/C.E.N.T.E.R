# Who talks to whom

_As of 2026-12-15._ Each row is one connection: who starts it, who answers,
what for, and how it's authenticated. There's no single sign-on: every app has
its own tokens and logins.

## The map

```mermaid
flowchart TB
  subgraph Brain
    argos[(Argos /v1)]
    engines[llama.cpp fork · whisper fork · Kokoro · sidecars]
    node[argos-node on 2nd PC]
  end
  subgraph Memory
    overseer[(Overseer)]
    wiki[(Wiki vault + MCP bridge)]
  end
  faith[F.A.I.T.H]
  titan[T.I.T.A.N]
  hands[titan-hands]
  orb[Pondering Orb]
  studio[Hermes Studio]
  hermes[Hermes Agent]
  um[UpstreamManager]
  forge[Forgejo]
  auto[A.U.T.O hub]
  agents[A.U.T.O agents]
  bmo[B.M.O]
  omi[Omi]
  allg[ALLGlance]
  coin[Coinpile]
  plaid[Plaid connector]
  firefly[Firefly III]
  ha[Home Assistant]
  dash[D.A.S.H + phone app]
  atlas[A.T.L.A.S truckd]
  fw[Sophos firewall]
  radio[Radio Tower]
  shop[Workshop]

  argos --> engines
  node -- heartbeat --> argos
  faith & titan & orb & studio & hermes & omi & coin & auto & overseer --> argos
  faith --> ha & wiki & allg & coin & orb
  faith -- studio tools --> studio
  titan --> hands
  studio --- hermes
  um --> forge
  hermes --> forge
  agents -- dial out --> auto
  auto -- push --> overseer
  agents -- API + SNMP, read only --> fw
  fw -- syslog --> auto
  dash --> faith & titan & atlas & orb & ha
  dash -- gadget ws --> hermes
  atlas -- sync --> overseer
  faith & atlas & radio -- bots --> mm[Mattermost]
  radio -- gateway, read --> titan & auto & overseer
  radio -- faith_ask, household --> faith
  titan -- signed hook --> radio
  radio -- push --> overseer
  radio -- stand-ups --> wiki
  orb -- stand-ups --> radio
  shop -- dispatch --> forge
  wnode[workshop-node on a hive child] -- long poll --> shop
  overseer -. read key .-> shop
  plaid --> firefly
  coin --> firefly & plaid
  omi --> wiki & allg
  overseer -. collects .-> argos & ha & faith & titan & omi & bmo
```

## Model traffic (everything → Argos)

| From | Argos name(s) | `X-Argos-App` | Sends `low` for | Notes |
|---|---|---|---|---|
| F.A.I.T.H | `faith` (+ lean model) | `FAITH` | project threads, turns that went to the background | over `ai_net` |
| T.I.T.A.N | `titan-guard`, `titan-agent`, `titan-fallback` | `titan` | self-heal triage | guard is small, agent is the main model |
| A.U.T.O | `auto-decide`, `auto-chat`, `auto-fallback` | `auto` | the decision model, the chat model's first look at an incident | |
| Overseer | embedder, reranker, decision model | `overseer` | daily and live embedding runs | Wizard picks them on Overseer's page from Argos's `/v1/models` |
| Hermes Agent | any | `hermes`, only if set in its config (`model.default_headers`) | nothing | runs on the Hermes box with host networking, so it uses `<unraid-ip>`, not the name `argos` |
| Hermes Studio | `studio-caveman` (commit summaries) and chat models | `hermes-studio` (commit summaries) | nothing | |
| Orb (the Golem) | any | `orb` | morning brief, market research | |
| Coinpile | any | `coinpile` | AI categories | home-network servers only |
| Alexandria | any | `Alexandria` | priority 0 work (embeddings, story bible, summaries, Minerva's suggestions); GM and live transcript send `high` | home-network servers only |
| Radio Tower | `radio` | `radio` | everything (stand-up, picking an op) | optional; off with `RADIO_MODEL_CALLS=off` |
| UpstreamManager | any | `upstream-manager` | memory work (facts, day logs, cleanup) | |
| Odysseus | any | `Odysseus` | nothing | self-hosted servers only |
| Omi | `whisper-1`, `omi`, `omi-embed`, optional voice model (`/upstream/<model>/embed`) | `omi` | summaries, embeddings, retries (hold-to-ask sends `high`) | new code (omi-local PR #40); off with `OMI_MODEL_CALLS=off`. The old fork sent no headers |
| Hermes image tool (`image_gen` plugin `openai`) | `img-pixel`, `img-sdxl`, ... | as Hermes | nothing | set `image_gen.openai.base_url` to Argos `/v1`; pictures come from ComfyUI |
| Any app, 3D | `mesh-dnd`, `mesh-image`, ... | its own | nothing | `/v1/meshes/generations`, answers a GLB; Argos runs it on ComfyUI through `argos-comfy` |

How Argos uses these headers: `low` never makes Argos unload another app's
model; the call waits for room. `high` only counts from a key with scheduler
access `control`. A person waiting on an answer sends no priority. See
Argos's [apps and the scheduler](https://github.com/Wizard815/argos/blob/main/docs/kb/guides/routing/apps-and-the-scheduler.md).
Overseer records Argos's scheduler (`GET /api/schedule/status`) each time it
changes, so training data shows which app held which model when.

Argos itself starts model engines and, through `argos-node`, uses a second
PC's GPUs. Argos's sidebar switch can stop all model traffic (503
`argos_paused`), and its Callers page shows who called what.

## App to app

| From → To | What for | How |
|---|---|---|
| FAITH → Home Assistant | lights, locks, sensors, voice | HA token per view |
| FAITH → wiki | read/write notes | MCP, per-person or household wiki token |
| FAITH → ALLGlance | calendar and tasks | MCP/REST, `alg_` person or household token |
| HA, kiosks, phone calendars → ALLGlance | events (dayGLANCE, Household, Family), two-way | CalDAV `/caldav`, Basic with an `alg_` token as the password (planned, PR 2) |
| FAITH → Coinpile, Orb, Immich, Homebox | money summary, tasks, photos, inventory | each app's own token; private items hidden from kids |
| FAITH → Hermes Studio | projects and jobs for Wizard only | Studio account `owner: wizard`; Studio calls back on FAITH `/mcp` |
| Radio Tower → T.I.T.A.N, A.U.T.O, Overseer | answers to @mentions, A.U.T.O problems, A.U.T.O fix proposals | run gateway with `radio` keys: T.I.T.A.N read (role friend), A.U.T.O read+run, Overseer read; never approve |
| Radio Tower → FAITH | `@faith` answers (Wizard's asks only by default) | her `/mcp` `faith_ask`, household token |
| Radio Tower → wiki | stand-ups into Wizard's own raw/sources; kitchen lines into household/daily only if switched on | `/family-mcp`, Wizard's member token |
| Orb → Radio Tower | the stand-up panel | `GET /v1/standups`, `RADIO_STANDUP_TOKEN` |
| FAITH, Hermes → Radio Tower | posting and reading rooms | Radio Tower `/mcp`, a desk key each |
| T.I.T.A.N → Radio Tower | needs_owner, self_fix, back_up | signed hook in `notify.hooks` (HMAC, own secret) |
| Radio Tower → Overseer | every post | `/api/ingest`, stored as `import:radio` |
| FAITH → faith-remote | another PC's MCP tools as one connector | remote dials in with a link token |
| HA voice → FAITH | speech to text, wake words | Wyoming |
| FAITH, Hermes, phone brain → Atlas | truck status, weather, lights, fob, hotspot as tools | MCP at truckd `/mcp`, read or owner token; every call logged, synced to Overseer |
| Atlas → Forgejo | self-updates from signed releases, parked on home Wi-Fi or a cable only | Forgejo releases API, optional read token, ed25519-signed `SHA256SUMS` |
| T.I.T.A.N → titan-hands | start/restart/list containers, AMP games | private network, its own allowlist |
| T.I.T.A.N → Hermes | incident webhook | signed hook |
| Argos → argos-train | Models -> Train: one LoRA job at a time on the card Argos picks | `:8196` on `ai_net`, bearer `ARGOS_TRAIN_KEY` |
| Argos → Overseer | training set for Models -> Train | `GET /api/dataset?split=sft`, `read` token |
| T.I.T.A.N → Overseer | `house_history`: catch-up embed, then search of house sources | `POST /api/embed`, `GET /api/search`, `lookup` token |
| T.I.T.A.N checks → apps | health, uptime, Uptime Kuma, Gatus | HTTP/TCP |
| T.I.T.A.N and Overseer deep checks → Home Assistant, Plex, Hermes box | Checkmk-style OK/WARN/CRIT and numbers | HA long-lived token, `X-Plex-Token`, Hermes API key (optional, full key); GETs only |
| Orb → Unraid agent, Docker proxy, Kuma, UpstreamManager, Studio, Argos, wiki, Milaclone, *arr | the Orb's panels | read-only tokens |
| Hermes Studio ↔ Studio | federation: messages and tasks between Studios | pairing code, Ed25519-signed requests |
| Hermes / UpstreamManager → Forgejo | repos, runner jobs | `FORGE_URL`/`FORGE_TOKEN`; jobs get a read-only token only |
| Coinpile → Firefly III, Plaid connector | read money, remote-control bank sync | Firefly token, connector admin |
| Plaid connector → Firefly III | approved accounts and transactions | Firefly token |
| Omi → wiki, ALLGlance, Argos, Hermes, Studio, Orb, Coinpile | opt-in per user in Omi settings (old fork) | each app's token |
| Omi (new) → Overseer, ALLGlance, wiki, Mattermost, Radio Tower; hold-to-ask and wake words → FAITH | conversations, day summaries, to-dos (done synced back), calendar plans (dayGLANCE, edits and cancels sent too), summaries, recap DM, pendant news (post-only `omi` desk), answers | retrying outbox; Overseer ingest token, the person's own ALLGlance/wiki/FAITH tokens, bot token |
| Hermes, FAITH, Studio → Omi (new) | read one person's conversations | `/mcp`, `omi_read_` key |
| A.U.T.O agents → A.U.T.O hub | reports, fix jobs | agents dial out; join keys; stick keys are look-only |
| T.I.T.A.N → A.U.T.O hub | the owners' A.U.T.O tab: machines, looks, fixes, Yes/No | run gateway `/v1/runs`, `titan` key; `approve` scope for the Yes; owners only |
| Hermes, scripts → A.U.T.O, T.I.T.A.N, Overseer | start, follow, stop runs | run gateway, one bearer key per caller ([run gateway](run-gateway.md)) |
| fan-bridge → Argos | what each MI50 holds and for which app, loading and queued requests, to pace the fans (optional) | `GET /api/schedule/status`; key with scheduler access `read` |
| A.U.T.O agent → Sophos firewall | link, services, licences, tunnels | XML API with a read-only user and pinned certificate, SNMP (v3 best); only `<Get>` |
| Sophos firewall → A.U.T.O hub | logs: gateway, IPS/ATP, sign-ins, health | syslog UDP/TCP 5140, only from `AUTO_SYSLOG_FROM`; findings land on the watching machine |
| A.U.T.O hub ↔ Hermes Studio | read, look, propose | `/mcp` with `AUTO_MCP_TOKEN`; proposals wait for Yes |
| B.M.O ← agents | start a game test run | one shared MCP endpoint, `BMO_TOKEN` |
| B.M.O → Argos | vision playtest: a game-playing model (Lumine2) looks at frames and sends keys (PR 2, off unless set) | `/v1/chat/completions`, `BMO_VISION_KEY`, low priority |
| B.M.O → Workshop | run containers for Godot tests, runner and live view through the port proxy | `/api` as caller `bmo`, `WORKSHOP_KEY_BMO` |
| B.M.O → Forgejo | repo, branch, folder and build pick lists (read only); a Forgejo runner starts test plans with `scripts/bmo-plan.sh` (PR 2) | Forgejo API + git with the read-only `BMO_GIT_TOKEN`; runner → `POST /api/plans/{name}/run` with `BMO_TOKEN` |
| L.A.B (Live Argos Board) → Argos | runs speed chats, checklists and llama-bench on each PC, reads GPUs | HTTP, Argos key from an env var named in `benchboard.yaml` |
| Harnesses → getmytools → MCP servers | a model asks for tools in plain words; getmytools hands over one to three and calls them | `/mcp` or `/api` with `GMT_KEY_<NAME>`; upstream keys in `servers.json` env names; decision model via Argos |
| L.A.B → Workshop | shows and steers the queue on its `/workshop` page | `/api`, `WORKSHOP_KEY` |
| Studio-cli → Argos, Hermes Studio | the model; Studio's chats, project coordinators and MCP servers | `/v1` with `ARGOS_URL`; `STUDIO_URL` + `STUDIO_TOKEN`, MCP gateway only for servers a super admin exposed |
| Studio-cli → Radio Tower, Workshop, run gateways | rooms, jobs and clean-room workspaces, look-ups and fix proposals on A.U.T.O, T.I.T.A.N, Overseer | their `/mcp` and `/v1/runs` with a key per app; it never answers an approval |
| Hermes Studio → Studio-cli | Studio-cli as a chat agent | Studio's built-in plugin starts `studio-cli acp` on the Studio machine |

## Login (Authentik)

One family login since 2026-12-13 ([Authentik](../systems/authentik.md)).
Every app below keeps its own local admin login as a break-glass.

| From → To | What for | How |
|---|---|---|
| Immich, Mealie, Forgejo, Grafana, Mattermost, Homebox, Audiobookshelf → Authentik | "Sign in with Authentik" | OIDC; role from the Authentik group where the app has roles (Forgejo, Grafana, Mealie: `admin`) |
| Cloudflare Access → Authentik | login method for every public admin route | OIDC, `groups` claim; Access policy "Admin" accepts group `admin` |
| Reverse proxy → Authentik | login in front of admin tools that have none of their own (and Argos's UI, Radio Tower, Odysseus) | forward auth, domain mode, embedded outpost; `admin` group only; API paths bypass |
| Authentik → Pondering Orb | Orb sits behind Authentik | proxy provider, `admin` only |
| Reverse proxy → gated apps | who is signed in | `X-authentik-username`, `-groups`, `-email` headers plus the shared `X-Authentik-Gate` secret. F.A.I.T.H, T.I.T.A.N, ALLGlance, Coinpile, Overseer and Radio Tower turn them into their own session; Alexandria's code is ready but off |
| Authentik → FAITH, HA, wiki, ALLGlance, Coinpile | roster | read-only report (`roster/sync.sh`); adding a person is done by hand |

Not on Authentik, on purpose: Home Assistant, Vaultwarden, Obsidian LiveSync,
MCP servers, the Plaid gateway, Plex, Seerr, Hermes.

## Devices

| From → To | What for | How |
|---|---|---|
| D.A.S.H → Hermes Agent | voice chat, cards, approvals | WebSocket `hermes-gadget.v1` on `:8765/gadget` |
| D.A.S.H → FAITH | family view, Yes/No for held actions, Projects | paired like a wall screen; one token for the phone, one for the ESP |
| D.A.S.H → T.I.T.A.N | glance of services | `GET /api/glance`, read-only token |
| D.A.S.H → Orb, Home Assistant | today, tasks; chosen HA entities | tokens; HA toggles off by default |
| D.A.S.H ↔ A.T.L.A.S | truck data, fob, remote start, files | dash-mod v1 frames over ESP-NOW (via Lil_Guy), MQTT or BLE; owner actions over truckd HTTP |
| DASH phone → DASH gateway → truckd, T.I.T.A.N, Omi, FAITH | reach home and the truck from the road; truck brain home tools | HTTPS `/api/v1/*`, the phone's gateway token only; the gateway holds its own tokens, never confirms FAITH changes ([gateway/](https://github.com/Wizard815/D.A.S.H/tree/main/gateway)) |
| S.C.R.E.E.N → A.T.L.A.S | the same truck data; Ask FAITH via `POST /api/ask` | truckd API + owner token, MQTT |
| A.T.L.A.S → home | trip records, files, live state | Overseer, Unraid share, Home Assistant (MQTT discovery) |
| A.T.L.A.S → brain | "Ask the truck" | home Argos first, else the phone (Termux model), else cloud (off by default) |

## What Overseer collects

Pull collectors: Argos (captures, metrics, callers, scheduler), Home Assistant, Unraid,
Docker, Hermes, FAITH (action log), Omi (transcripts, day summaries,
memories; the new Omi pushes to `/api/ingest` instead), T.I.T.A.N (events with pseudonyms), Immich (counts only), fan-bridge,
Forgejo (PR diffs and reviews, opt-in), deep checks of Home Assistant, the
house, Plex and the Hermes box (state and numbers).

Push in: A.U.T.O (metrics, findings, timeline, Sophos firewall log counts and notable lines as `import:sophos`), Arbiter's Media Doctor,
A.T.L.A.S trips, relays from other machines, and anything via `/api/ingest`.

Never collected for training: money apps (Coinpile, Firefly, Plaid).
