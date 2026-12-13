# labs

A personal lab: a stand-in homelab where FAITH, T.I.T.A.N and Overseer run
together before they touch the real house. A "month" of random events is
scored, and findings go to `notes/` and get fixed in the app's own repo.

- **Repo:** [Wizard815/labs](https://github.com/Wizard815/labs) (private, Go + bash)
- **Runs on:** anywhere; ports 9700 to 9799
- **Status:** built, as of 2026-12-13

## What runs

| Piece | What |
|---|---|
| `cmd/labworld` | fake homelab: 10 containers behind a Docker API, health pages, Home Assistant with a month of history |
| `cmd/meter` | OpenAI-compatible proxy to OpenRouter with a dollar cap (default $1) |
| FAITH | four fake people (admin, parent, kid-pro, kid-lite) with a fake wiki, ALLGlance and HA |
| T.I.T.A.N + titan-hands | healing through labworld's Docker |
| Overseer | collecting all of it into Postgres |
| `cmd/benchboard` | L.A.B, the Live Argos Board (below) |

## L.A.B (Live Argos Board)

L.A.B is a live benchmark and demo board for the PCs behind Argos. Each PC
works through a plan of speed chats, Argos checklists and llama-bench runs,
and the board shows them side by side. It also keeps rankings and run logs,
cycles boards on a TV (`/tv`), makes Panel UI style videos, and watches
Workshop's queue (`/workshop`).

- **Runs on:** Unraid, port 9740, one container for both PCs
- It was called benchboard. Only the name on its pages changed: the
  program, the `benchboard` container, its appdata folder, `benchboard.yaml`
  and the `BENCH_*` env vars keep the old name.

| Talks to | Why | How |
|---|---|---|
| Argos | runs the tests on each PC, reads GPUs | HTTP, Argos key from an env var |
| Workshop | shows and steers the queue | `/api`, `WORKSHOP_KEY` |
| Forgejo | render jobs for videos (optional) | Actions dispatch, one-off link back |

This is the one labs app built to drive the real house.

## Rules that matter

- Fakes only. Nothing talks to the real homelab, except L.A.B when Wizard
  deploys it.
- Every model call goes through the meter.
- A failed check is a finding about the app: fix it there with a test.

## Where to read more

[README](https://github.com/Wizard815/labs/blob/main/README.md) and
[docs/benchboard.md](https://github.com/Wizard815/labs/blob/main/docs/benchboard.md)
(L.A.B) (private repo)
