# Overseer

The homelab's memory. It collects what every app does, takes in outside data,
keeps it all in one Postgres + pgvector database with embeddings for search,
holds the other apps' tokens in an encrypted vault, and exports
conversations as fine-tuning sets. The long-term goal: enough data to train a
model on how this house works.

- **Repo:** [Wizard815/overseer](https://github.com/Wizard815/overseer) (private, Go)
- **Runs on:** Unraid, port 8099, with its Postgres either beside it or inside it (all-in-one option) and a read-only Docker socket proxy; Grafana on 3033 (optional)
- **Status:** built; capture on the real box still has gaps, as of 2026-12-03

## What it does

- **Collectors** pull from Argos, Home Assistant, Unraid, Docker, Hermes,
  FAITH, Omi, T.I.T.A.N, Immich, fan-bridge and Forgejo.
- **Ingest** (`/api/ingest`, `/api/import`) takes pushes: A.U.T.O metrics and
  findings, Media Doctor, the truck, relays.
- **Search** by meaning or keywords; page through records.
- **Training sets:** SFT and DPO as JSONL or Parquet, redacted by default.
  A "Ready to train?" panel counts what's there against targets.
- **Timeline:** releases, trainings, fixes, incidents; "what's new since the
  last release".
- **Telemetry:** monthly tables plus an hourly rollup kept for years.
- **Relay mode:** an Overseer on another machine forwards records home.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | captures, metrics, callers; the embedder | pull; `/v1` |
| every collected app | its data | read-only tokens from the vault |
| [A.U.T.O](auto.md), [A.T.L.A.S](atlas.md), [Arbiter](arbiter.md) | pushes | ingest tokens |

## Rules that matter

- Admin-only (Wizard). Never a login for family or friends.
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
