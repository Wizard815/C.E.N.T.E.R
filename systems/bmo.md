# B.M.O

**Button Mashing Operator.** A Godot game test lab. Agents (Hermes, Claude
Code, Forgejo CI, anything that speaks MCP) start throwaway test runs of a
game over one shared MCP endpoint. Each run is a fresh container with Godot,
a virtual screen and Godot MCP Runtime, so an agent can play the game, take
screenshots, press keys and profile it. People watch on the Godot Dashboard.

- **Repo:** [Wizard815/B.M.O](https://github.com/Wizard815/B.M.O) (Go)
- **Runs on:** Unraid, port 8070, one container: the lab and its own rootless Docker for test runs
- **Status:** built; Unraid deploy untested, GPU runs on hold, as of 2026-12-03

## What it does

- Runs with hardware profiles (server, desktop, laptop, low-end, potato) and
  an FPS cap, to see how a game copes on weak machines.
- Records every step, log, frame rate, CPU and memory.
- Shares the server politely: capped as a group, waits while Unraid is busy.

## Talks to

| Who | Why | How |
|---|---|---|
| agents | start and drive runs | `/mcp`, `BMO_TOKEN` |
| [Overseer](overseer.md) | run history | `BMO_READ_TOKEN`, `/api/runs` (collector not built) |
| [Forgejo](forge.md) | CI smoke tests | `scripts/ci-smoke.sh` |

## Rules that matter

- Runs never touch Unraid's Docker; no host sockets or folders in runs.
- Runs are locked down: no capabilities, limits on memory, CPU, processes.
- Tests must never slow Unraid's other work.

## Where to read more

[docs/setup.md](https://github.com/Wizard815/B.M.O/blob/main/docs/setup.md),
[docs/api.md](https://github.com/Wizard815/B.M.O/blob/main/docs/api.md),
[docs/gpu.md](https://github.com/Wizard815/B.M.O/blob/main/docs/gpu.md)
