# Overseer

The homelab's memory. It collects what every app does, takes in outside data,
keeps it all in one Postgres + pgvector database with embeddings for search,
holds the other apps' tokens in an encrypted vault, and exports
conversations as fine-tuning sets. The long-term goal: enough data to train a
model on how this house works.

- **Repo:** [Wizard815/overseer](https://github.com/Wizard815/overseer) (private, Go)
- **Runs on:** Unraid, port 8099, one container: Postgres and a read-only Docker gate run inside it; Grafana on 3033 (optional; signs in with [Authentik](authentik.md), group `admin` → Admin, `parent` → Viewer)
- **Status:** built; capture on the real box still has gaps, as of 2026-12-04

## What it does

- **Collectors** pull from Argos, Home Assistant, Unraid, Docker, Hermes,
  FAITH, Omi, T.I.T.A.N, Immich, fan-bridge and Forgejo.
- **Ingest** (`/api/ingest`, `/api/import`) takes pushes: A.U.T.O metrics and
  findings, Media Doctor, the truck, relays.
- **Search** by meaning or keywords; page through records.
- **Embeddings once a day**, at 03:00 by default (`EMBED_AT`; `live` embeds
  as records come). New data is found by keyword until then. A catch-up
  (`POST /api/embed`, or **Embed now** on the page) embeds what waits right
  away, newest first. Training sets catch up first.
- **Training sets:** SFT and DPO as JSONL or Parquet, redacted by default.
  A "Ready to train?" panel counts what's there against targets.
- **Timeline:** releases, trainings, fixes, incidents; "what's new since the
  last release".
- **Telemetry:** monthly tables plus an hourly rollup kept for years.
- **Relay mode:** an Overseer on another machine forwards records home.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | captures, metrics, callers, scheduler status (`/api/schedule/status`, a record on each change); the embedder (daily runs send `X-Argos-Priority: low`) | pull; `/v1`; key with scheduler access `read` |
| every collected app | its data | read-only tokens from the vault |
| [Radio Tower](radio-tower.md) | every post (`import:radio`); `@overseer` lookups | Radio Tower pushes to `/api/ingest`; run gateway key `radio` (read: `search`) |
| Home Assistant, Plex, Hermes box | deep checks (Checkmk style, the same code as T.I.T.A.N): state and numbers every minute into telemetry, a record when a state changes | `HA_TOKEN`, `PLEX_TOKEN`, optional `HERMES_API_KEY`; GETs only |
| [A.U.T.O](auto.md), [A.T.L.A.S](atlas.md), [Arbiter](arbiter.md) | pushes | ingest tokens |
| Hermes or a script | status, readiness, search, catch-up embed | run gateway, `OVERSEER_GATEWAY_KEY_<CALLER>`; search and embed run as a `lookup` caller ([run gateway](../docs/run-gateway.md)) |
| [T.I.T.A.N](titan.md) | looks back (`house_history`) | T.I.T.A.N calls `POST /api/embed` then `GET /api/search` with a `lookup` token: house sources only (`OVERSEER_LOOKUP_SOURCES`), no chats, no Home Assistant, no export |

## Rules that matter

- Admin-only (Wizard). Never a login for family or friends. A `lookup` token
  lets T.I.T.A.N catch up and search the house sources, nothing else.
- Read-only toward other apps; apps never need it to work.
- No guessed models: Wizard picks embedder, reranker and decision model on
  the page.
- Training data never carries personal data. Money apps are excluded.

## Where to read more

[docs/sources.md](https://github.com/Wizard815/overseer/blob/main/docs/sources.md),
[docs/connections.md](https://github.com/Wizard815/overseer/blob/main/docs/connections.md),
[docs/training.md](https://github.com/Wizard815/overseer/blob/main/docs/training.md),
[docs/timeline.md](https://github.com/Wizard815/overseer/blob/main/docs/timeline.md),
[docs/relay.md](https://github.com/Wizard815/overseer/blob/main/docs/relay.md)
(private repo: needs access)
