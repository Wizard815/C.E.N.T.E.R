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
- **Deep checks (Checkmk style):** Home Assistant (unavailable entities,
  cameras, updates), house air and motion, Plex (streams, converting,
  libraries; never who is watching) and the Hermes box (gateway, chat
  platforms, scheduled jobs). Besides up and down they can say "needs a look"
  (amber): one inbox note and a `needs_look` hook, never triage or self-heal.
  The checks are a stdlib-only package (`internal/svccheck`) that Overseer
  keeps a copy of, ready for A.U.T.O if it joins T.I.T.A.N.
- Docker discovery: found containers show up look-only.
- Its own logins: friend, family, owner roles; passwords, lockout.

## Talks to

| Who | Why | How |
|---|---|---|
| titan-hands | the only process with the Docker socket and AMP login | private network, its own allowlist. A remote one on another PC dials home ([hive](../docs/hive.md)) |
| [Argos](argos.md) | `titan-guard`, `titan-agent`, `titan-fallback` | `/v1` |
| Hermes | incident hooks (`needs_owner`, `self_fix`, `back_up`, `needs_look`), quiet mode | signed webhook |
| [Radio Tower](radio-tower.md) | the same incident events; answers `@titan` asks | another entry in `notify.hooks`, own secret; run gateway key `radio` (read, role friend) |
| Hermes box | deep check | `GET /health`; with the optional key (Hermes's full `API_SERVER_KEY`, no read-only key exists) also `/health/detailed`, `/api/jobs` |
| Home Assistant, Plex | deep checks | long-lived HA token; `X-Plex-Token`; GETs only |
| [A.U.T.O](auto.md) | the A.U.T.O tab, owners only: machines, problems, looks, fixes and their Yes | A.U.T.O's run gateway with `TITAN_AUTO_URL`/`TITAN_AUTO_KEY`; the owner's name goes with each answer |
| Hermes or a script | board, problems, check, and fixes for keys that may say Yes | T.I.T.A.N's own run gateway, `TITAN_GATEWAY_KEY_<CALLER>`; callers act with `TITAN_GATEWAY_ROLE_<CALLER>` and never see personal services |
| [D.A.S.H](dash.md) | glance | `GET /api/glance`, read-only |
| [Overseer](overseer.md) | events for training data | Overseer pulls `/api/events`; pseudonyms, not names |
| [Overseer](overseer.md) | `house_history`: what happened lately | T.I.T.A.N asks for a catch-up embed, then searches; `lookup` token in `TITAN_OVERSEER_TOKEN`; owner only by default, never the room |

## Rules that matter

- No shell, ever. A new fix is a new named action, checked in titan and again
  in titan-hands.
- Guard model first, fails closed. The allowlist is the real wall.
- The room is public to everyone signed in, so `/titan` there runs as a
  friend with no personal services.
- The A.U.T.O tab is owners only, never the room. A.U.T.O keeps its own list
  and its own Yes.

## Where to read more

[docs/actions.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/actions.md),
[docs/connect.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/connect.md),
[docs/models.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/models.md),
[docs/overseer.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/overseer.md),
[docs/deep-checks.md](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/deep-checks.md)
