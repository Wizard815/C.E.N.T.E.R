# Omi

A wearable plus phone and desktop apps that capture conversations, transcribe
them, and turn them into memory you can search and chat with. Wizard runs a
self-hosted fork with the cloud parts swapped for the lab's own.

- **Repo:** [Wizard815/omi-local](https://github.com/Wizard815/omi-local) (fork of Omi)
- **Runs on:** Unraid (`omi-host` backend)
- **Status:** running; self-hosting audit still has open items, as of 2026-12-03

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | models | `/v1` |
| [Wiki](wiki.md) | conversations into the household wiki | MCP bridge |
| [ALLGlance](allglance.md) | tasks both ways, family calendar widget | CalDAV, MCP |
| Hermes, Studio, Odysseus, Coinpile, Orb | optional links | per user in Omi settings |
| [F.A.I.T.H](faith.md) | suggestions | `omi` token kind |
| [Overseer](overseer.md) | transcripts, day summaries, memories | read-only dev key (25 transcript reads an hour) |

## Rules that matter

- **PRs only.** omi-local's own rules ask for PRs with merge commits, not
  direct pushes to `main`.
- The Flutter app (`app/`) has its own long-running work; check before
  editing it.
- Phones run small models (Gemma 4 E2B/E4B) on a lean path with no tools.

## Where to read more

[AGENTS.md](https://github.com/Wizard815/omi-local/blob/main/AGENTS.md)
and `omi-host/` in the repo
