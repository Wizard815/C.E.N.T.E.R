# Fan bridge

Drives HPE iLO chassis fans from GPU temperatures. iLO can't see add-in GPUs
like the MI50, so on its own it never spins up for them. fan-bridge reads the
GPU sensors every second and raises iLO's minimum fan speed when they get busy
or hot. It can also run a JBOD's drive-bay fans on an ESP32.

- **Repo:** [Wizard815/ilofanmonitorgpu](https://github.com/Wizard815/ilofanmonitorgpu)
- **Runs on:** Unraid (HPE ML350 Gen10, iLO 5), port 5000
- **Status:** running, as of 2026-12-03

## Talks to

| Who | Why | How |
|---|---|---|
| iLO | set fan minimum | iLO API |
| [Overseer](overseer.md) | temps and fan speeds | `/metrics`, Overseer pulls |

`FAN_BRIDGE_TOKEN` guards every write; nothing can be changed until it's set.
