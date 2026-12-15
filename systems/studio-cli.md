# Studio-cli

Wizard's own terminal agent: Hermes Studio in a terminal. One static program
whose main tool is bash, made for local open-weight models. It works alone on
any OpenAI-compatible model server, and it links to the house when the
addresses are set.

- **Repo:** [Wizard815/hermes-studio](https://github.com/Wizard815/hermes-studio), folder `packages/studio-cli` (Go, its own module)
- **Runs on:** any PC or server as `studio-cli` (Linux, macOS, Windows builds; Termux on Android). The Studio Docker image has it. No port: it only dials out.
- **Status:** built, version 0.5.0 on main. Tried against the real Studio, Argos, Workshop, Radio Tower and A.U.T.O in a cloud lab and on paid models. Not tried on the MI50s or a real phone, as of 2026-12-15

## What it does

- **Chats in a terminal** with tools: bash (also background jobs), file read,
  write and edit, pictures, web fetch and search, a to-do list, helper agents.
  Sound, video and documents go to the model when it can take them.
- **A permission wall in code.** Modes `plan`, `ask`, `edits`, `lite` and
  `full`, allow and deny rules, and commands that can wreck a machine or read
  keys are always asked. With nobody to ask, the answer is no.
- **A clean room.** `--sandbox docker` runs every command in a throwaway
  container. `--sandbox workshop` uses a [Workshop](workshop.md) workspace on
  another machine and brings changed files back when asked.
- **Long chats on small contexts:** a digest without a model call, a `recall`
  tool for what was cut, a loop cutter, hooks, skills.
- **Inside Studio.** Studio lists it as an agent you can pick for a chat (a
  built-in Studio plugin). The plugin starts the real program, so the tools
  and the wall are the same as in a terminal.
- **One coordinator chat per PC** (can be turned off) that can ask the other
  saved chats on that PC.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | the model, and optionally Argos's MCP tools | `/v1` with `ARGOS_URL`/`ARGOS_API_KEY`; `/mcp` only with `STUDIO_CLI_ARGOS_MCP=on` |
| [Hermes Studio](hermes.md) | read, ask and start Studio chats, leave a note for a project coordinator; use the MCP servers Studio already has | `STUDIO_URL` + `STUDIO_TOKEN`; the MCP gateway `/api/studio/mcp-gateway` is off until `STUDIO_MCP_GATEWAY=on` and a super admin exposes each server |
| [Hermes Studio](hermes.md) (the other way) | Studio runs Studio-cli as a chat agent | the plugin starts `studio-cli acp` (Agent Client Protocol on stdin/stdout); approvals show as Studio's cards |
| [Radio Tower](radio-tower.md), [Workshop](workshop.md) | post and read in rooms; run jobs and workspaces | their `/mcp`, `STUDIO_RADIO_URL`/`_KEY`, `STUDIO_WORKSHOP_URL`/`_KEY` |
| [A.U.T.O](auto.md), [T.I.T.A.N](titan.md), [Overseer](overseer.md), [Workshop](workshop.md) | look things up and propose fixes | the [run gateway](../docs/run-gateway.md), `STUDIO_CLI_RUNS_<NAME>_URL`/`_KEY` |
| a text classifier (optional) | flag text from the web or MCP that tries to steer the model | `STUDIO_CLI_GUARD_URL`, `POST /predict` |

## Rules that matter

- The wall is the mode, the rules and the clean room. The classifier and the
  lite mode's word checks are tripwires only.
- It never answers a run gateway approval. A fix it starts on A.U.T.O or
  T.I.T.A.N waits for Wizard's Yes on that app's own page.
- Money apps are never offered through Studio's MCP gateway.
- In Studio, a chat on a Studio model gets none of the Studio server's keys.
  Studio-cli's own setup on the machine is off by default and for super
  admins only. In Full Access, what Studio-cli would still ask about is
  refused, not auto-approved.
- A model with full access on a machine that holds keys can read them. Use
  the clean room for unattended runs.
- Secrets in env vars only.

## Where to read more

- [docs/studio-cli.md](https://github.com/Wizard815/hermes-studio/blob/main/docs/studio-cli.md): install, every command and setting, what goes wrong, test results
- [packages/studio-cli](https://github.com/Wizard815/hermes-studio/tree/main/packages/studio-cli): the code
- [plugins/builtin/studio-cli](https://github.com/Wizard815/hermes-studio/tree/main/plugins/builtin/studio-cli): the Studio agent plugin
