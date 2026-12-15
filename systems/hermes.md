# Hermes (Agent and Studio)

Wizard's coding and operations agent and its workspace.

- **Hermes Agent** (fork of Nous Research's agent): the agent itself, with
  skills, memory, plugins and gateways. Fork-only homelab notes live in
  `homelab/`.
- **Hermes Studio** (fork of Ekko Studio): the web workspace around it: chats,
  Projects with threads, a browser panel the chat model drives, terminal,
  sandboxes, MCP directory, federation between Studios.

- **Repos:** [Wizard815/hermes-agent](https://github.com/Wizard815/hermes-agent), [Wizard815/hermes-studio](https://github.com/Wizard815/hermes-studio)
- **Runs on:** the Hermes box (moving off the old NUC to a new machine); also packaged as one Unraid container (port 6060)
- **Status:** running, as of 2026-12-03

## What Studio adds

- **Projects:** Claude-like projects with a coordinator, threads (each with a
  worktree and branch), a board with live PR status, project memory.
- **Chats talk to each other:** a chat can ask another chat and get an answer.
- **Browser panel:** one browser, driven by the chat model (not a second
  model); you watch it live.
- **Sandboxes:** throwaway containers on their own rootless Docker, internet
  only through an allowlist proxy, never the LAN. They can also go on
  [Workshop](workshop.md): there the network is off unless a profile turns it
  on, and on means the whole network (no proxy there yet).
- **Federation:** Studios pair with a one-time code and pass messages and
  tasks.
- **Git forges:** pick GitHub or Forgejo per project.
- **Studio-cli:** the same idea in a terminal, and an agent you can pick for a Studio chat. [page](studio-cli.md)
- Reply styles: emoji (default) and caveman.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | models | Hermes uses `<unraid-ip>` because it runs with host networking |
| [Forgejo, UpstreamManager](forge.md) | repos, runner jobs | `FORGE_URL`/`FORGE_TOKEN` |
| [D.A.S.H](dash.md) | voice, cards, approvals on the handheld | `gadget` plugin WebSocket on 8765 |
| [F.A.I.T.H](faith.md) | FAITH starts Studio projects for Wizard; Studio calls FAITH's `/mcp` | Studio account, person token |
| [T.I.T.A.N](titan.md), [A.U.T.O](auto.md) | incidents, audits | webhooks, MCP |
| [Workshop](workshop.md) | sandboxes on Workshop (caller `hermes`) | `/api` with `STUDIO_WORKSHOP_URL`/`STUDIO_WORKSHOP_KEY` |
| [Overseer](overseer.md) | agent runs for training | Overseer reads the Hermes folder |
| Omi, Orb, UpstreamManager | links and status | their tokens |

## Rules that matter

- A Studio only drives the Hermes on its own disk. Federation passes messages,
  not control.
- The Unraid Studio image is built on the upstream Hermes, so fork-only
  changes don't reach it unless built from the fork.
- Don't add a second-model browser agent; improve the chat model's tools.
- Ask Wizard before installing third-party plugins.

## Mods

See [docs/mods.md](../docs/mods.md#hermes-plugins-and-skills) for plugins
and skills.

## Where to read more

- Studio: [docs/](https://github.com/Wizard815/hermes-studio/tree/main/docs)
  (`projects.md`, `browser-panel.md`, `sandbox.md`, `forge.md`, `docker.md`)
- Agent: [homelab/ARGOS.md](https://github.com/Wizard815/hermes-agent/blob/main/homelab/ARGOS.md)
