# labs

A personal lab: a stand-in homelab where FAITH, T.I.T.A.N and Overseer run
together before they touch the real house. A "month" of random events is
scored, and findings go to `notes/` and get fixed in the app's own repo.

- **Repo:** [Wizard815/labs](https://github.com/Wizard815/labs) (private, Go + bash)
- **Runs on:** anywhere; ports 9700 to 9799
- **Status:** built, as of 2026-12-03

## What runs

| Piece | What |
|---|---|
| `cmd/labworld` | fake homelab: 10 containers behind a Docker API, health pages, Home Assistant with a month of history |
| `cmd/meter` | OpenAI-compatible proxy to OpenRouter with a dollar cap (default $1) |
| FAITH | four fake people (admin, parent, kid-pro, kid-lite) with a fake wiki, ALLGlance and HA |
| T.I.T.A.N + titan-hands | healing through labworld's Docker |
| Overseer | collecting all of it into Postgres |

## Rules that matter

- Fakes only. Nothing talks to the real homelab.
- Every model call goes through the meter.
- A failed check is a finding about the app: fix it there with a test.

## Where to read more

[README](https://github.com/Wizard815/labs/blob/main/README.md) (private repo)
