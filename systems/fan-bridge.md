# Fan bridge

Drives HPE iLO chassis fans from GPU temperatures. iLO can't see add-in GPUs
like the MI50, so on its own it never spins up for them. fan-bridge reads the
GPU sensors every half second and holds the hottest junction and HBM at or
under a target (85 °C by default) with the least fan it can, then hands the
fans back to iLO. It can watch Argos to see models load, answer and unload,
and it can run a JBOD's drive-bay fans on an ESP32.

- **Repo:** [Wizard815/ilofanmonitorgpu](https://github.com/Wizard815/ilofanmonitorgpu)
- **Runs on:** Unraid (HPE ML350 Gen10, iLO 5), port 5000
- **Status:** running, as of 2026-12-07

## Talks to

| Who | Why | How |
|---|---|---|
| iLO | set fan minimum | iLO API |
| [Argos](argos.md) | what each MI50 holds, for which app, loading and queued requests (optional) | `GET /api/schedule/status` (falls back to `/running` + `/api/inflight`), fan-bridge pulls; `ARGOS_API_KEY` with scheduler access `read` |
| [Overseer](overseer.md) | temps and fan speeds | `/metrics`, Overseer pulls |
| Docker (Unraid) | thermal guard: restart/stop listed engines at 95 °C junction (optional, off by default) | `fan-bridge-docker-proxy`, restart-only socket proxy (`POST=1`, `ALLOW_RESTARTS=1`, `CONTAINERS=0`) |

`FAN_BRIDGE_TOKEN` guards every write; nothing can be changed until it's set.

What goes wrong: without a model list (`argos_models`), models on other cards
or GPU nodes also count as "busy" and keep the fans from coming down. If
Argos is unreachable, fan-bridge falls back to the GPUs' own power and busy %.
