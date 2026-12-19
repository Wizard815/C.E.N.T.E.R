# ALLGlance

The family's calendar, tasks and life events as one surface. It gathers the
GLANCE family of apps plus Vikunja into a single MCP + REST + CalDAV gateway,
scoped per person, so any agent can read and update the family's day from one
place.

- **Repo:** [Wizard815/ALLGlance](https://github.com/Wizard815/ALLGlance)
- **Runs on:** Unraid, one container; gateway on 8090, WebDAV on 8091
- **Status:** running; events CalDAV (`/caldav`) built in [PR 2](https://github.com/Wizard815/ALLGlance/pull/2), not deployed, as of 2026-12-19

## Talks to

| Who | Why | How |
|---|---|---|
| [F.A.I.T.H](faith.md), Claude, HA | calendar and tasks | MCP/REST with `alg_` person or household tokens |
| [Omi](omi.md) | tasks both ways | CalDAV, MCP |
| calendar apps (to-dos) | sync | CalDAV `/dav`, passes through to Vikunja's own login |
| [Home Assistant](home-assistant.md), kiosks, DAVx5, Thunderbird (events) | dayGLANCE plus the Household and Family calendars, two-way | CalDAV `/caldav`, any username, an `alg_` token as the password |

## Rules that matter

- A `private` label or `#private` tag hides an item from the household view.
  CalDAV doesn't enforce private labels.
- `/dav` (Vikunja) is to-dos only. Events live on `/caldav`: dayGLANCE (admin and
  person tokens only; repeating days, imported events and deletes are read-only) and
  the gateway's own calendars, each with its own read and write list of tokens
  (`scripts/calendars.mjs`).
- A forward-auth proxy in front must let `/dav` and `/caldav` through: calendar apps
  can't do a browser sign-in.
- Port 8090 and 8091 clash with Alexandria and Odysseus defaults.

## Where to read more

[docs/integrations.md](https://github.com/Wizard815/ALLGlance/blob/main/docs/integrations.md),
[docs/caldav.md](https://github.com/Wizard815/ALLGlance/blob/main/docs/caldav.md) (after PR 2 merges)
