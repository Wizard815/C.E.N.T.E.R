# T.I.T.A.N

**Timely Intelligence for Tasks, Answers, and Navigation.** A status board and
help desk for friends and family who use the homelab. Like Uptime Kuma with
more on each card, plus a chat that can fix the common things itself.

- **Repo:** [Wizard815/T.I.T.A.N](https://github.com/Wizard815/T.I.T.A.N) (Go)
- **Runs on:** Unraid, port 8130; `titan-hands` on a private network next to it
- **Status:** built, as of 2026-12-04. The DASH glance is in open [PR #1](https://github.com/Wizard815/T.I.T.A.N/pull/1).

## What it does

- Cards per service with uptime, plus extra info: game servers in AMP
  (players online), Plex streams, Seerr requests, download queues, which model
  Argos has loaded.
- Your own chat plus a shared `#room` (swearing masked); `/titan` asks it in
  the room.
- Named fixes only: check now, start, restart, run a sync, read recent
  problems. The person presses Yes.
- **Self-heal:** may start or restart a listed service that went down, once
  an hour.
- Triage when something goes down: reads logs and a playbook, picks a listed
  fix or asks Wizard.
- Docker discovery: found containers show up look-only.
- Its own logins: friend, family, owner roles; passwords, lockout.

## Talks to

| Who | Why | How |
|---|---|---|
| titan-hands | the only process with the Docker socket and AMP login | private network, its own allowlist. A remote one on another PC dials home ([hive](../docs/hive.md)) |
| [Argos](argos.md) | `titan-guard`, `titan-agent`, `titan-fallback` | `/v1` |
| Hermes | incident hooks, quiet mode | signed webhook |
| [D.A.S.H](dash.md) | glance | `GET /api/glance`, read-only |
| [Overseer](overseer.md) | events for training data | Overseer pulls `/api/events`; pseudonyms, not names |
| [Overseer](overseer.md) | `house_history`: what happened lately | T.I.T.A.N asks for a catch-up embed, then searches; `lookup` token in `TITAN_OVERSEER_TOKEN`; owner only by default, never the room |

## Rules that matter

- No shell, ever. A new fix is a new named action, checked in titan and again
  in titan-hands.
- Guard model first, fails closed. The allowlist is the real wall.
- The room is public to everyone signed in, so `/titan` there runs as a
  friend with no personal services.

## Where to read more

[docs/actions.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/actions.md),
[docs/connect.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/connect.md),
[docs/models.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/models.md),
[docs/overseer.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/overseer.md)
