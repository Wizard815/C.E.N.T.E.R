# Argos

The model hub. One OpenAI-compatible endpoint (`/v1`) for every local model:
ask for a model by name and Argos starts its `llama-server`, places it on the
GPUs with room, and unloads what isn't needed. Every app's model calls go
through it.

- **Repo:** [Wizard815/argos](https://github.com/Wizard815/argos) (grew from llama-swap)
- **Runs on:** Unraid, port 8080 inside `ai_net` (LAN port: check the box, notes say 8081)
- **Status:** built and running, as of 2026-12-07

## What it does

- **Launch command builder and profiles:** tune each model's `llama-server`
  flags; each profile shows up as its own model. The same builder also runs
  on its own as [Argos Builder](argos-builder.md), for llama-swap, LiteLLM
  and Open WebUI configs.
- **GPU scheduler** with live monitoring and benchmarks (ROCm and NVIDIA).
- **Aliases:** apps ask for names like `faith`, `titan-agent`, `auto-decide`;
  Wizard points each at a real model. Several aliases can share one loaded
  model, so they cost no extra VRAM.
- **Captures:** stores each request and answer (SQLite or Postgres) for
  Overseer at `GET /api/captures`. Off unless `store.captures.enabled`.
- **Callers page:** who called which model, by address, key and app.
  Machines can be named and blocked.
- **Serving switch:** one sidebar switch stops all model traffic (503).
- **Apps and the scheduler:** apps read `GET /api/schedule/status` (what is
  loaded, which app uses each model, what waits) and send
  `X-Argos-Priority: low|high` on a request. A key's "scheduler access" is
  `read` (default), `control` (load, unload, keep, holds, high) or `none`.
  Every app of Wizard's sends `X-Argos-App` and `low` for background work
  (table in [connections](../docs/connections.md#model-traffic-everything--argos)),
  as of 2026-12-07.
- **GPU nodes:** `argos-node` on a second PC sends heartbeats and lends its
  GPUs; models get a machine list.
- **Engines:** fronts the mx-llama.cpp fork, the whisper.cpp fork, Kokoro
  (voice) and sidecar engines it starts on demand.
- **Train (Models -> Train):** makes a LoRA from Overseer's training set or a
  `.jsonl` on one MI50, through the `argos-train` container
  ([docker/train](https://github.com/Wizard815/argos/tree/main/docker/train)).
  Off until Wizard turns on Training allowed. Default base: Gemma 4 12B.
  Built 2026-12-13, tested on CPU with tiny models only.
- Has its own assistant, MCP endpoint and Prometheus `/metrics`.

## Talks to

| Who | Why | How |
|---|---|---|
| every app | model calls | `/v1`, API keys per app |
| model engines | run models | starts processes or sidecar containers; SSH servers |
| argos-node | second PC's GPUs | node heartbeat, shared node token |
| Overseer | captures, metrics, callers | Overseer pulls |
| T.I.T.A.N, FAITH, scripts | plan calls around what is loaded | `GET /api/schedule/status` with their key; `control` keys may load/unload/keep |
| Odysseus | its Cookbook launch commands become Argos profiles | |
| argos-train | train a LoRA on one card | `http://argos-train:8196`, `ARGOS_TRAIN_KEY` (same value both sides) |
| Overseer | training set for Train | `GET /api/dataset?split=sft`, read token in `OVERSEER_TOKEN` |

## Rules that matter

- Apps never name a real model; they use an Argos name.
- Argos can't add a system prompt per alias. A persona (like L.I.N.K) has to
  live in the app that chats.
- `admin` can't log in with the default password; `/mcp` needs a key once a
  password is set. Postgres sits on its own `argos_db` network.
- Keys never open Settings -> Security, Providers or MCP. Scheduler access
  only limits keys once the page has a password; without one those paths are
  open to anyone on the network.

## Where to read more

- [README](https://github.com/Wizard815/argos/blob/main/README.md),
  [docs/configuration.md](https://github.com/Wizard815/argos/blob/main/docs/configuration.md),
  [docs/kb/](https://github.com/Wizard815/argos/tree/main/docs/kb) (guides, incl. GPU nodes)
- Model picks: one shared main model (Gemma 4 26B-A4B suggested) plus a small
  always-on one (Gemma 4 E4B) for guards and quick voice. Not decided.
