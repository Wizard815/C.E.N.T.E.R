# Omi

A wearable pendant that hears conversations, plus a phone app and a server
that turn them into transcripts, summaries, memories and to-dos for each
person in the house. Everyone who wears a pendant uses it; Wizard runs it.

- **Repo:** [Wizard815/omi-local](https://github.com/Wizard815/omi-local)
- **Runs on:** Unraid, one container `omi`, port 8125 (new code); the old
  fork used 8085, 8790 and 8181
- **Status:** being rebuilt, as of 2026-12-18. New code is in
  [PR #40](https://github.com/Wizard815/omi-local/pull/40) and will take
  over `main`. The old fork still runs until it is swapped. The phone app
  has not run on a phone yet.

## What it does

- The pendant keeps its **stock firmware**. The Android app reads its
  Opus audio over Bluetooth, keeps it in a spool on the phone, and uploads
  batches to the server.
- The server (Go, SQLite) cuts out speech, has Argos write it down, groups
  it into conversations by quiet gaps, and summarizes them (title, summary,
  memories, to-dos, tags).
- Search by words and meaning, a day view, Ask my day.
- Pendant button (stock firmware sends only tap, double tap and release):
  - a tap starts or ends a **marked talk**, kept apart from the **day
    summary** (all other talk of the day written up as one, in the evening);
  - a double tap pauses or resumes recording (mute plus a dimmed light);
  - a short hold, then speak: a question. FAITH answers with the person's
    own token, or Argos answers from their own talks plus their ALLGlance
    calendar and tasks;
  - holding 3 s turns the pendant off (firmware).
- **Wake words** (off by default): "FAITH, …" or "Omi, …" in the wearer's
  own voice becomes an ask. FAITH still asks her own Yes for changes. Talk
  without the name never acts.
- **Other people's talk:** "Not about me" sets a talk aside; single pieces
  can be fixed or hidden. Prompts keep other people's facts about their own
  lives out. Heard words are data: the summary model has no tools.
- A later talk can **move or cancel** a plan heard earlier; the change goes
  to ALLGlance (title and day; ALLGlance takes no time).
- **Calendar** page from ALLGlance, plus plans Omi heard ("dentist Thursday
  at 3"), which go to the ALLGlance calendar after a tap or on their own.
- **Voice labels** ("Voice 2", or a name) from an Argos speaker model, and
  **Only mine**: talk where the wearer's own voice never speaks keeps no
  memories, to-dos or plans. Tested with a stand-in model only.
- Pendant settings (mute, light, mic gain, buzz) on the page and in the app.
  The consumer pendant has a vibration motor, no speaker.
- A daily look at BasedHardware's firmware releases; Devices shows when an
  update is out (updating is done with nRF Connect on the phone).
- Phone app: Omi page tab (House for admins), today widget with a Mark button.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | `whisper-1` speech, `omi` summaries and answers, `omi-embed` search | `/v1`, Omi's own key, `X-Argos-App: omi`, `X-Argos-Priority` low/high |
| [F.A.I.T.H](faith.md) | hold-to-ask and "FAITH, …" wake word answers | `/api/chat` with the person's own `fapp_` token; Yes questions shown, never confirmed |
| [Overseer](overseer.md) | each summarized conversation | push to `/api/ingest?name=omi` (ingest token); admins on, members opt in |
| [ALLGlance](allglance.md) | to-dos as tasks (done synced both ways every 10 min), plans as dayGLANCE calendar entries, the Calendar page | REST `/api/allglance/tasks` and `/days/<date>`, the person's `alg_` token (not CalDAV) |
| [Wiki](wiki.md) | summaries into the person's folder | bridge `/family-mcp`, `memory_add_source`, the person's token |
| Mattermost | evening recap DM | bot token |
| [Radio Tower](radio-tower.md) | pendant news only (battery low, gone quiet, firmware), in the office | `POST /v1/posts` with the `omi` desk key; the desk can post, never read (radio-tower PR #1) |
| Hermes, FAITH, Studio | read one person's conversations | Omi `/mcp`, `omi_read_` key |
| [D.A.S.H](dash.md) gateway | truck brain `omi_search` | old API today; moves to `/mcp` |
| ALLGlance gateway | its Omi adapter | old `/v1/mcp` today; moves to `/mcp` with an `omi_read_` key |
| GitHub | pendant firmware releases, once a day | public API, no token; `OMI_FIRMWARE_CHECK=off` stops it |

All pushes go through a retrying outbox, so Omi works when the others are down.

## Rules that matter

- **PRs only** on omi-local `main`, with merge commits.
- **Stock firmware.** Don't change `omi/`; the app must speak the normal
  pendant protocol.
- **People are walls in code.** Keys and sessions see one person. The admin
  manages people but can't read their conversations.
- **FAITH with the person's own token**, never the household one.
- **Never lose words.** When Argos is down or Model calls are off, audio is
  kept and written down later.
- Model calls switch: House page, or `OMI_MODEL_CALLS=off`.
- Moving from the old fork: Overseer's old pull collector, FAITH's Omi
  connector (old `/v1/mcp`) and the D.A.S.H gateway need changes, listed in
  the repo's `docs/setup.md`. Nothing is imported from the old data.

## Where to read more

On the PR branch until it merges:
[README](https://github.com/Wizard815/omi-local/blob/main/README.md),
[AGENTS.md](https://github.com/Wizard815/omi-local/blob/main/AGENTS.md),
`docs/design.md`, `docs/setup.md`, `docs/api.md`, `docs/android.md`.
