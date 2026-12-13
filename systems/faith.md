# F.A.I.T.H

**Family Agent for Intelligent Tasks & Help.** The family's assistant ("she")
and front door: a home screen for every app, and an agent that can use them.
Home Assistant is her hands; Argos is her brain. Runs entirely on the lab.

- **Repo:** [Wizard815/F.A.I.T.H](https://github.com/Wizard815/F.A.I.T.H)
- **Runs on:** Unraid, port 8097 (one container: server, web app and the wake words on port 10400), plus a Home Assistant integration
- **Status:** built, as of 2026-12-04. Family projects are in open [PR #1](https://github.com/Wizard815/F.A.I.T.H/pull/1).

## What it does

- Chat and voice for the whole family: wall tablet, phone, laptop, HA voice
  (Wyoming speech-to-text, wake words), Mattermost (personal, family, parents
  chats), Android and desktop apps.
- **Household view vs person view**, decided by who is signed in.
- Roles: admin, parent, kid-pro, kid-lite.
- Approvals and confirmations for risky actions (locks, alarms), then an
  action log.
- Connectors: Home Assistant, the wiki, ALLGlance, Coinpile, Orb, Immich
  (photos), Homebox (inventory), Hermes Studio (Wizard only), faith-remote
  (another PC's tools), ntfy notifications.
- **Family wall calendar** (`faith-wall-card` in HA): the family's HA
  calendars by week, day or month, coloured by person, with dinner, chores,
  points and countdowns. Private calendars show only to their own person.
  Notes anyone can leave, a Zone Mode chore timer (can call an HA script),
  and family photos from Immich when it's quiet. The shared screen only works
  from the home network (`wall.nets`).
  See [docs/wall.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/wall.md).
- **Lean mode** for small phone-class models: short prompt, few tools.
- **Goals file** per person (TELOS idea): kept in mind in their own chats only.
- **Backups:** `faith export`, `faith restore`, `faith restore-drill`
  (plain JSON, no sign-in secrets).
- **Mattermost voice notes:** a voice message is heard by Argos's
  speech-to-text and answered with a voice file from its text-to-speech.
- Family projects (PR #1): a background project per person plus Family and
  Parents, with handoffs between them.

She reads [house tags](../docs/tags.md) in what people say: the model gets
a `Tags:` line with `{6:30pm}` worked out to a full time and Home Assistant's
areas as places. `tags:` in config (or `FAITH_TAG_APPS`, `FAITH_TAG_PLACES`)
adds names.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | the model | `faith` alias over `ai_net` |
| Home Assistant | the house, calendars, meal plan, weather | token per view; only calendars listed in `connectors.homeassistant.calendars` |
| [Wiki](wiki.md), [ALLGlance](allglance.md) | notes, calendar, tasks | MCP with the view's token |
| [Radio Tower](radio-tower.md) | posts kitchen news; answers Wizard's `@faith` asks | a `type: mcp` connector (household token only); Radio Tower calls her `/mcp` `faith_ask` with a household token |
| [Coinpile](money.md), [Orb](orb.md), Immich, Homebox | money, tasks, photos, inventory | each app's token |
| [Hermes Studio](hermes.md) | projects and jobs for Wizard | one Studio account, `owner: wizard` |
| [D.A.S.H](dash.md) | family view on the handheld | paired like a wall screen |
| [Overseer](overseer.md) | action log for training data | Overseer pulls with an admin person token |

## Rules that matter

- Privacy comes from tokens. The household view never gets a person's token;
  group chats answer with household or parents tokens.
- Every tool call goes through `Agent.wrap` (approval, confirmation, log).
- Outward actions (send, post, share, buy) need the person's own words,
  quoted by a checker model with no tools and checked in code, or a Yes.
- Local models only; no cloud calls, no fonts or assets from the internet.

## Where to read more

[docs/architecture.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/architecture.md),
[docs/clients.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/clients.md),
[docs/home-assistant.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/home-assistant.md),
[docs/lean.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/lean.md),
[docs/checker.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/checker.md),
[docs/backup.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/backup.md),
[docs/immich.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/immich.md),
[docs/remote.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/remote.md),
[docs/roadmap.md](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/roadmap.md)
