# Pondering Orb

Wizard's personal command center, styled as a wizard's tower. One page to see
what he's working on, what's due, how the lab is doing and what the day
holds, with **the Golem**, an assistant that can read all of it. One Orb is one
person; someone else runs their own container.

- **Repo:** [Wizard815/pondering-orb](https://github.com/Wizard815/pondering-orb)
- **Runs on:** Unraid, port 8095; desktop app (Electron) and Android app with widgets
- **Status:** built and running, as of 2026-12-03

## What it does

- Tabs: Links (every app's web page), Main (projects, tasks, calendar, log,
  chores, uptime, app panels), Daily (morning brief), Journal (one page a
  day, can go to the wiki), and more.
- Picks: stock verdicts with a scorecard (the trading prediction log lives
  here, not in Overseer).
- Alerts over ntfy; widgets for the media stack and Immich.

## Talks to

| Who | Why | How |
|---|---|---|
| Unraid Management Agent, Docker (through its built-in read-only gate), Uptime Kuma | lab health, links | read-only |
| [Argos](argos.md) | the Golem's model | `/v1` |
| [Hermes Studio](hermes.md), UpstreamManager | agent work, upstream status | tokens |
| [Wiki](wiki.md), Milaclone, *arr apps, Plex, Firefly, Omi | panels | tokens |
| [F.A.I.T.H](faith.md), [D.A.S.H](dash.md) | tasks and glance | `ORB_API_TOKENS` |

## Where to read more

[docs/](https://github.com/Wizard815/pondering-orb/tree/main/docs)
(`apps.md`, `companions.md`, `links.md`, `picks.md`)
