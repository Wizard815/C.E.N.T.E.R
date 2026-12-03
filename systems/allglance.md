# ALLGlance

The family's calendar, tasks and life events as one surface. It gathers the
GLANCE family of apps plus Vikunja into a single MCP + REST + CalDAV gateway,
scoped per person, so any agent can read and update the family's day from one
place.

- **Repo:** [Wizard815/ALLGlance](https://github.com/Wizard815/ALLGlance)
- **Runs on:** Unraid, one container; gateway on 8090, WebDAV on 8091
- **Status:** running, as of 2026-12-03

## Talks to

| Who | Why | How |
|---|---|---|
| [F.A.I.T.H](faith.md), Claude, HA | calendar and tasks | MCP/REST with `alg_` person or household tokens |
| [Omi](omi.md) | tasks both ways | CalDAV, MCP |
| calendar apps | sync | CalDAV (passes through to Vikunja's own login) |

## Rules that matter

- A `private` label or `#private` tag hides an item from the household view.
  CalDAV doesn't enforce private labels.
- Vikunja CalDAV is tasks only; there's no shared events calendar yet.
- Port 8090 and 8091 clash with Alexandria and Odysseus defaults.

## Where to read more

[docs/integrations.md](https://github.com/Wizard815/ALLGlance/blob/main/docs/integrations.md)
