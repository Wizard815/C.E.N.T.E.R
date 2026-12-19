# B.M.O

**Button Mashing Operator.** A Godot game test lab. Agents (Hermes, Claude
Code, Forgejo CI, anything that speaks MCP) start throwaway test runs of a
game over one shared MCP endpoint. Each run is a fresh container with Godot,
a virtual screen and Godot MCP Runtime, so an agent can play the game, take
screenshots, press keys and profile it. People watch on the Godot Dashboard.

- **Repo:** [Wizard815/B.M.O](https://github.com/Wizard815/B.M.O) (Go)
- **Runs on:** Unraid, port 8070, one small container (the lab). Test runs live in [Workshop](workshop.md); standalone it can still keep its own rootless Docker
- **Status:** built; runs on Workshop tried end to end on cloud Docker (game, FPS, screenshots, live view); Unraid deploy untested, GPU runs on hold, as of 2026-12-19 (playtests, vision and the C# runner on PR 2)

## What it does

- Runs with hardware profiles (server, desktop, laptop, low-end, potato) and
  an FPS cap, to see how a game copes on weak machines.
- Records every step, log, frame rate, CPU and memory.
- Shares the server politely: capped as a group, waits while Unraid is busy.
- Playtests that write feedback like a tester ("cramped here", "this button
  does nothing", "health math is off"): button masher, to-do lists, advanced
  checks, presets, the game's own `bmo/tests`, replay tests, and a model that
  plays by sight (Lumine2 through Argos, in lockstep: the game pauses while
  the model looks). On [PR 2](https://github.com/Wizard815/B.M.O/pull/2), not
  merged yet (2026-12-13).
- C# (Godot .NET) games run on a second runner image with .NET (picked by
  itself when the game has a `.csproj`); GDScript games on the normal one.
  Other engines (Unity, Unreal) and exported Godot games: B.M.O runs the
  Linux build and plays it from outside (keys, mouse, screenshots, log), so
  the button masher, agents and the vision playtest work; to-do lists and
  advanced checks stay Godot only. Only tried with a small test game so far
  (PR 2, 2026-12-15).
- Challenges: a game prints `[bmo]` `try`/`done`/`fail` for its hard bits
  and B.M.O says "made it 2 of 14 tries", with a `too_hard` note under
  `BMO_CHALLENGE_PASS`. After a vision playtest an optional chat model on
  Argos (`BMO_REPORT_MODEL`) writes unverified notes (PR 2).
- Every playtest level (1, 2, 3, 5) gets that write-up, a video (ffmpeg in
  the runner), and a to-do helper model writes steps that must parse.
  Test plans (a game + playtests saved by name) run from the dashboard, an
  agent (`bmo_run_plan`) or a Forgejo runner (`scripts/bmo-plan.sh`), one
  at a time and never while the server is busy; no timers. A watch model
  may add one follow-up from a fixed list. `BMO_FORGE_URL` fills repo,
  branch, folder and build pick lists from Forgejo (PR 2, 2026-12-19).

## Talks to

| Who | Why | How |
|---|---|---|
| agents | start and drive runs | `/mcp`, `BMO_TOKEN` |
| [Workshop](workshop.md) | the run containers: one workspace per run, queue, limits, history | `/api` as caller `bmo` (`BMO_WORKSHOP_KEY` = `WORKSHOP_KEY_BMO`); runner API and noVNC through Workshop's port proxy (an exec relay, so runs have network off) |
| [Argos](argos.md) | the vision playtest's model (Lumine2 GGUF on an MI50) and chat models for write-ups, the to-do helper and the schedule watcher; the only model calls B.M.O makes, off unless set (PR 2) | OpenAI `/v1/chat/completions`, `BMO_VISION_URL` / `BMO_MODEL_URL` + keys, `X-Argos-Priority: low` |
| [Overseer](overseer.md) | run history | `BMO_READ_TOKEN`, `/api/runs` (collector not built) |
| [Forgejo](forge.md) | CI smoke tests | `scripts/ci-smoke.sh` |

## Rules that matter

- Runs never touch Unraid's Docker; no host sockets or folders in runs.
- Workshop's key stays with B.M.O; Workshop drops it before a request reaches the run.
- Runs are locked down: no capabilities, limits on memory, CPU, processes.
- Tests must never slow Unraid's other work.

## Where to read more

[docs/workshop.md](https://github.com/Wizard815/B.M.O/blob/main/docs/workshop.md),
[docs/setup.md](https://github.com/Wizard815/B.M.O/blob/main/docs/setup.md),
[docs/api.md](https://github.com/Wizard815/B.M.O/blob/main/docs/api.md),
[docs/gpu.md](https://github.com/Wizard815/B.M.O/blob/main/docs/gpu.md)
