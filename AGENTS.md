# C.E.N.T.E.R agent guide

C.E.N.T.E.R is Wizard's central wiki: Markdown only, no code. It explains how
all the other Wizard815 repos fit together. If you're an AI chat starting work
on any of them, read this repo first.

## How to learn the system fast

1. [docs/overview.md](docs/overview.md): the whole thing on one page.
2. [docs/glossary.md](docs/glossary.md): every name and nickname.
3. [docs/rules.md](docs/rules.md): the rules every app follows. They win over
   your own habits.
4. The page in `systems/` for the app you're touching, then that repo's own
   `AGENTS.md` and `docs/`. The repo is the truth; this wiki is the map.

## Layout

| Path | What |
|---|---|
| `README.md` | front page and index |
| `docs/` | cross-cutting pages: overview, glossary, connections, ports, rules, hive (adding computers), mods, repos, open items |
| `systems/` | one page per system, all in the same shape (below) |
| `LICENSE`, `docs/LICENSING.md` | PolyForm Shield 1.0.0 |

## Page shape for `systems/`

```markdown
# Name

One or two sentences: what it is and who uses it.

- **Repo:** link (clone folder name if it differs)
- **Runs on:** where, port
- **Status:** built / partly built / planned / idea, as of YYYY-MM-DD

## What it does
## Talks to
(table: other system, why, how: protocol and auth)
## Rules that matter
## Where to read more
(links into the repo's own docs)
```

## Updating the wiki

- When you change how an app connects (a new API, token, port, collector or
  mod), update its `systems/` page, `docs/connections.md` and
  `docs/ports.md` if needed, in the same sitting.
- Change the "as of" date on any page you check.
- New system: add a `systems/` page, a row in `README.md`, `docs/repos.md`
  and `docs/glossary.md`.
- Link to repo files with full GitHub URLs on the default branch.
- Keep sentences short and plain. Say what goes wrong, not just what works.
- Mark guesses as guesses. Don't invent ports or features: check the repo.

## Rules for this repo

- **Public repo.** Never write IP addresses, real hostnames, tokens,
  passwords, emails, or family members' names. Use `<unraid-ip>`,
  `<hermes-box>` and roles (admin, parent, kid).
- Leave personal repos Wizard keeps out of the wiki (for example the birthday
  site) unless Wizard asks.
- Markdown and Mermaid only. No build step, no scripts.
- Push straight to `main` is fine.
