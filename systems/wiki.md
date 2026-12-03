# The wiki (LLM will remember this)

A self-hosted Obsidian vault that AI agents and people keep together: the
household's curated wiki, short-term memory for the day, and a private space
per family member. Agents reach it over MCP. (C.E.N.T.E.R explains the
_system_; this vault holds the _household's_ knowledge.)

- **Repo:** [Wizard815/LLM-will-remember-this](https://github.com/Wizard815/LLM-will-remember-this) (the vault itself; Obsidian Git pushes it)
- **Runs on:** an Obsidian container on Unraid with the `llmwiki-mcp-bridge` plugin
- **Status:** running, as of 2026-12-03

## Layout

- `household/wiki/`: the shared wiki in PARA (projects, areas, resources,
  archive) plus logs.
- `household/daily/`, `inbox/`, `raw/`: short-term memory.
- `household/parents/`: grown-ups only.
- `people/<id>/`, `groups/<id>/`: private, gitignored, never in the repo.
- `schema/agents.md`: the rules every agent follows. `schema/family.md`:
  roles, tokens, visibility.
- `GRAPH.md`: the wiki as a knowledge graph, rebuilt hourly.

## Talks to

| Who | Why | How |
|---|---|---|
| [F.A.I.T.H](faith.md) | read and write notes | MCP with person or household token |
| [Omi](omi.md) | conversations | `/family-mcp` |
| [Orb](orb.md), Hermes Studio | journal pages, saved facts | tokens |

## Rules that matter

- Visibility is enforced per token in the bridge, not by asking nicely.
- Never link Immich `/share/` links; the bridge refuses them.
- The repo is public: private folders are gitignored.

## Where to read more

[schema/agents.md](https://github.com/Wizard815/LLM-will-remember-this/blob/main/schema/agents.md),
[schema/family.md](https://github.com/Wizard815/LLM-will-remember-this/blob/main/schema/family.md)
