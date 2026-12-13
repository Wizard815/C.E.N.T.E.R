# Workshop

Throwaway containers for apps and AI agents. An app or a chat model asks over
the API or MCP for a container with an image, CPUs, memory, maybe a GPU,
packages and files. Workshop runs it and gives back the log, the exit code and
the files in `/work/out`. It also keeps a searchable history.

- **Repo:** [Wizard815/workshop](https://github.com/Wizard815/workshop) (Go)
- **Runs on:** Unraid, one container with its own rootless Docker inside (`privileged`, `/dev/net/tun`), port 8175, on `ai_net`
- **Status:** built and tested against real Docker and a stand-in Forgejo, as of 2026-12-13 (workspace ports for B.M.O and nodes on other PCs added the same day; nodes tested with hub and node on one Docker only). Wizard's first build on Unraid is running now. Not tested: rootless Docker on Unraid, package installs, real Forgejo runners, GPUs.

## What it does

- **Jobs** run once and hand back the log, exit code and `/work/out`.
  **Workspaces** stay up: you can run commands in them and read or write
  files. They pause when quiet, and a `session` name gets the same one back.
- **Two backends.** `local` uses Workshop's own Docker, never the host's. It
  has a total CPU and memory budget and waits while the machine is busy.
  `forge` sends the job to the existing Forgejo runners by their labels
  (`ubuntu-latest`, `gpu`) and makes no new runners.
- **Nodes:** other PCs in the [hive](../docs/hive.md) run `workshop-node`
  (the same image in node mode). They dial out to Workshop and take runs
  when they have the most room or the GPU a run needs (`node: auto`, `here`
  or a PC's name). Limits, history and schedules stay on the main Workshop.
- **Worker sizes.** A request that leaves out CPUs, memory or GPU gets the
  CPU worker. If it looks like it needs a GPU (cuda, rocm, `-ngl` ...), it
  gets the GPU worker. A CPU job that fails with a GPU error is tried once
  more on the GPU worker. Each app can have its own size.
- **Named tests** live in a tests repo: `tests/<name>.yaml`, with their data
  in `tests/<name>/`.
- **History:** run folders hold the full log and files, and the newest are
  kept. `history.db` (SQLite) keeps every run and the end of its log.

## Talks to

| Who | Why | How |
|---|---|---|
| Apps (T.I.T.A.N, A.U.T.O, FAITH, Studio, L.A.B ...) | start jobs and workspaces | `/api`, `/mcp` or the run gateway `/v1`, each with its own key `WORKSHOP_KEY_<NAME>` and limits `WORKSHOP_LIMITS_<NAME>` |
| [B.M.O](bmo.md) | its Godot test runs: one workspace per run with `ports` (runner API, noVNC) | `/api` as caller `bmo`, limits with `ports=on,network=off`; B.M.O reaches the ports at `/api/runs/<id>/port/<port>/` with its key. Workshop gets there through an exec relay inside the run, so B.M.O runs have no network at all |
| [Forgejo](forge.md) | run jobs on the existing runners | Forgejo API (dispatch `workshop-run.yml`), `FORGE_TOKEN`; the runner fetches files and posts back over a one-off job link |
| [Overseer](overseer.md) | history and stats | read key `WORKSHOP_READ_TOKEN`: listings, `/api/history`, `/api/stats`; never logs |
| workshop-node (hive children) | run jobs and workspaces on another PC | the node dials out: long poll `/node/sync`, its own key `WORKSHOP_NODEKEY_<NAME>`; nothing listens on the node |
| [Argos](argos.md) | owns the MI50s | Workshop gets no MI50 unless Wizard says so (docs/gpu.md) |

Built callers: Hermes Studio (sandboxes on Workshop, network off unless a
profile turns it on), the labs L.A.B (Live Argos Board) and B.M.O. Not built yet: the
A.U.T.O sandbox op, the T.I.T.A.N owner action, the FAITH connector and the
Overseer collector. They should keep the network off too; Workshop's
[docs/apps.md](https://github.com/Wizard815/workshop/blob/main/docs/apps.md)
says when each app may turn it on.

## Rules that matter

- Never the host's Docker socket and never host folders. Files are copied in.
- Each app sees only its own runs. Keys are stored as hashes. Listings carry no logs.
- Runs drop capabilities and get `no-new-privileges` plus CPU, memory, pids and shm limits.
- Runs have no network by default (2026-12-13). A request turns it on with
  `network: true`, only if the caller's limits allow it (`network=off` never
  may). Every caller leaves it off unless a run needs it. Packages and
  Forgejo-runner jobs need it.
- Turning `network` on reaches the LAN today: there's no egress filter yet.
- `internal/gateway` stays identical with A.U.T.O, T.I.T.A.N and Overseer.

## Where to read more

- [README](https://github.com/Wizard815/workshop/blob/main/README.md)
- [API](https://github.com/Wizard815/workshop/blob/main/docs/api.md), [config](https://github.com/Wizard815/workshop/blob/main/docs/config.md), [GPUs and worker sizes](https://github.com/Wizard815/workshop/blob/main/docs/gpu.md), [Forgejo](https://github.com/Wizard815/workshop/blob/main/docs/forgejo.md), [nodes](https://github.com/Wizard815/workshop/blob/main/docs/nodes.md), [limits per app](https://github.com/Wizard815/workshop/blob/main/docs/apps.md)
