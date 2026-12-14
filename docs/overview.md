# The whole system on one page

_As of 2026-12-03._

Wizard's homelab is one Unraid server (with AMD MI50 GPUs) plus a few other
machines, running a family of apps Wizard built or forked. They're meant to
work as one system: one model hub, one memory, a few front doors for people,
and devices that reach all of it.

## The machines

| Machine | What runs there |
|---|---|
| **Unraid server** | almost everything: Argos and its model engines, Overseer, FAITH, T.I.T.A.N, Orb, Coinpile, ALLGlance, the wiki's Obsidian container, Home Assistant, Immich, Homebox, Forgejo, B.M.O, the A.U.T.O hub, the media stack. 2 or more MI50s for models, an NVIDIA P4 |
| **Second PC** | 1 more MI50 with its own llama.cpp. Joins Argos as a GPU node; can also host a remote titan-hands, an Overseer relay and faith-remote. How to add one: [Join the hive](hive.md) |
| **Hermes box** | Hermes Agent and Hermes Studio (moving from an Intel NUC to a new machine, and also packaged as one Unraid container) |
| **Wizard's Windows PC, Pi, others** | an A.U.T.O agent each |
| **The truck** | A.T.L.A.S: a Pi 3B+ ("Big_Mama"), an ESP32C6 bridge ("Lil_Guy"), a reserve battery ("The_Juice") |
| **Handhelds** | D.A.S.H (ESP32 touchscreen), phones (DASH app, FAITH app, Orb app, Omi app) |

## The layers

```
           people ──────────────────────────────────────────────────────────────
  family & friends: FAITH, T.I.T.A.N        Wizard: Orb, Hermes Studio, A.U.T.O, Overseer
           devices: D.A.S.H, S.C.R.E.E.N, Omi, phones, Home Assistant voice
           ─────────────────────────────────────────────────────────────────────
  brain    Argos  (every model call; aliases like faith, titan-agent, link)
             └─ engines: mx-llama.cpp fork, whisper.cpp fork, Kokoro, sidecars
  hands    Home Assistant (house) · titan-hands (Docker, allowlist) · A.U.T.O agents (machines)
  memory   Overseer (everything that happened, for search + training) · the wiki vault (what we know)
  apps     ALLGlance (calendar/tasks) · Coinpile + Firefly (money) · Immich · Homebox · Alexandria · media
  code     Hermes Agent/Studio · UpstreamManager · Forgejo · B.M.O · labs
  truck    A.T.L.A.S (truckd on the Pi) ↔ D.A.S.H, S.C.R.E.E.N, phone; syncs home to Overseer/Unraid/HA
```

## How a normal request flows

1. Someone asks FAITH "turn off the porch light" from the kitchen tablet.
2. FAITH decides it's the household view (shared screen), so it uses the
   household tokens, never a person's.
3. FAITH asks Argos for a model (`faith` alias). Argos loads it on the GPUs if
   needed and records the call.
4. The model calls a tool; FAITH's `Agent.wrap` checks approval and
   confirmation, runs it in Home Assistant, and logs it.
5. Overseer later collects Argos's capture, FAITH's action log and Home
   Assistant's history. That's training data for a model that knows the house.

## What each piece is for (one line each)

| System | One line |
|---|---|
| [Argos](../systems/argos.md) | one OpenAI-compatible `/v1` for every local model; schedules GPUs; logs every call |
| [L.I.N.K](../systems/link.md) | idea: FAITH's male counterpart, Wizard's alone; may become the main model behind T.I.T.A.N and Overseer |
| [F.A.I.T.H](../systems/faith.md) | the family's assistant and front door; HA is its hands, Argos its brain |
| [T.I.T.A.N](../systems/titan.md) | status board and help desk for friends and family, with safe named fixes |
| [Pondering Orb](../systems/orb.md) | Wizard's personal command center: tasks, day, lab health, the Golem assistant |
| [Omi](../systems/omi.md) | wearable + apps that capture conversations into memory (self-hosted fork) |
| [Overseer](../systems/overseer.md) | the homelab's memory: collects everything, vault for tokens, exports training sets |
| [The wiki](../systems/wiki.md) | Obsidian vault of household knowledge, reached over MCP with per-person privacy |
| [A.U.T.O](../systems/auto.md) | Wizard's multi-machine auditor: rules first, small model, chat model last |
| [Hermes](../systems/hermes.md) | Hermes Agent (Wizard's coding/ops agent) and Hermes Studio (its web workspace, projects, browser) |
| [UpstreamManager + Forgejo](../systems/forge.md) | fork/upstream management and the private Git forge with runners |
| [B.M.O](../systems/bmo.md) | Godot game test lab over MCP |
| [D.A.S.H](../systems/dash.md) | pocket ESP32 touchscreen + one phone app; everything else plugs in as mods |
| [S.C.R.E.E.N](../systems/screen.md) | in-dash ESP32-S3 touchscreen for the truck, DASH's brother, with Ask FAITH (own repo, early) |
| [A.T.L.A.S](../systems/atlas.md) | the truck's own small homelab, syncs home |
| [ALLGlance](../systems/allglance.md) | family calendar, tasks, life events as one MCP + REST + CalDAV surface |
| [Money](../systems/money.md) | Coinpile (friendly Firefly III view + agent + trading) and the Plaid-to-Firefly connector |
| [Alexandria](../systems/alexandria.md) | tabletop RPG app for the game table, local AI |
| [Home Assistant](../systems/home-assistant.md) | the house's hands, voice pipelines and the admin Homelab dashboard; model setup in [the LLM setup](llm-setup.md) |
| [Home apps](../systems/home-apps.md) | Home Assistant, Immich, Homebox, the *arr media stack, ntfy, Mattermost (the chat hub for the whole AI stack) |

## Where the data lives

- **What happened** (calls, actions, events, telemetry): Overseer, Postgres +
  pgvector. Money apps are kept out of training on purpose.
- **What we know** (notes, people, projects): the wiki vault. People's private
  folders never reach Git.
- **Each app's own state**: in its own container (SQLite or Postgres).
- **Secrets**: env vars in each app; Overseer's encrypted vault holds the
  tokens it uses to collect.
