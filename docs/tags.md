# House tags

One way to tag things, the same in every app. Wizard writes them; models and
people read them. As of 2026-12-13.

| Write | Means | Example |
|---|---|---|
| `[plex]` `[PLEX]` | an app or service, any case | `[alexandria] is slow` |
| `[kitchen]` | a place, same as `#kitchen` | `lights in the [kitchen]` |
| `[[Some Note]]` | wiki style: an app or place too, and an unknown name is a page or note | `[[Garage Plan]]` |
| `#kitchen` | a place, when the place list has it | `dinner in the #kitchen` |
| `#backups` | a topic, for anything else | `#backups ran fine` |
| `{6:30pm}` | an exact time; the app works out the date and zone | `{tomorrow 6pm}`, `{friday 7:30pm}`, `{Dec 24 5pm}`, `{tomorrow}` |
| `at 6:30pm`, `7pm`, `tomorrow 6pm` | a time in plain words, found too | `Plex went down at 3pm` |
| `"dinner"` `'dinner'` | an event, only when the same sentence has a time | `"dinner" #kitchen {6:30pm}` |
| `@faith` `@titan` | asks an assistant or a person, never a time | `@auto look pc1` |

## How times are read

- `{braces}` are the exact mark. The app turns them into a full time, like
  `2026-12-12T18:30:00-06:00`, in the house's time zone (`TZ`). That is what the
  model sees, so it doesn't have to guess.
- A clock alone is today. A weekday is the next one; today counts.
  `next friday` skips today. `Dec 24` is the next Dec 24.
- `tonight at 7` is 7 pm. A bare `7` anywhere else is not a time.
- In plain words a day alone (`today`, `tomorrow`) is not tagged, and a clock
  like `5:30` needs `at` in front. So "version 5:30" and "went down today" stay
  text. Inside braces both work.
- `{after dinner}` is still a time tag, with no time worked out. The model is
  told it couldn't be read.
- In Radio Tower a post's times are read against when it was posted, so
  "tomorrow" stays the day after.

## What doesn't get tagged

- Anything in `` `code` ``, links and email addresses.
- `#12` (a tag starts with a letter), `page#top`, `&#39;`.
- Quotes without a time in the sentence. People quote all the time.
- `{"json": 1}`: braces with quotes or other symbols.

## Where the lists come from

- **Apps:** every app knows the house apps (Argos, FAITH, T.I.T.A.N, A.U.T.O,
  Overseer, Radio Tower, Hermes, Workshop, B.M.O, Alexandria, Orb, Plex, Home
  Assistant, Unraid, Immich, Mattermost, Forgejo, Uptime Kuma, and a few more).
  Money apps are left out on purpose. Each app adds its own names.
- **Places:** Home Assistant's areas (FAITH reads them with the caller's own
  token), plus a list in config.
- Names match loosely: `[T.I.T.A.N]`, `[titan]` and `[Titan]` are the
  same; `#living_room` matches the area "Living Room".
- An unknown `[name]` stays plain text: single brackets are common in normal
  writing (`[sic]`, `[INFO]`, `[x]`, markdown links `[text](url)`). Wizard
  chose single brackets on 2026-12-12; `[[name]]` still works, and an unknown
  `[[name]]` is a link. An unknown `#name` is a topic. Nothing fails.

## Rules

- **Tags are names, never orders.** A tag never runs anything. `[plex]` in a
  post doesn't restart Plex; fixes still need Wizard's Yes in the app that owns
  them.
- **Tags don't widen what anyone sees.** A tag is found in text a person or a
  desk could already read. The kitchen is scrubbed before tags are read.
- **One set of rules.** The parser is copied, not shared as a library: Go in
  Radio Tower, TypeScript in FAITH. Both run the same cases file. Change the
  rules in both, and in this page.

## Where it's built

| App | What it does with tags | Status |
|---|---|---|
| Radio Tower | every post comes back with `tags`; `?tag=plex` on `/v1/posts` and `tag` on `radio_read`; the page shows them as chips; MCP reads list them under each post | built 2026-12-13 |
| FAITH | the model gets a `Tags:` line for each message, with times worked out and HA areas as places | built 2026-12-13 |
| T.I.T.A.N, the wiki, Pondering Orb | not yet. Copy the Go or TS parser and its cases file | planned |

## Where to read more

- [Radio Tower `internal/tags`](https://github.com/Wizard815/radio-tower/tree/main/internal/tags) (Go, with `testdata/cases.json`)
- [FAITH `server/src/tags.ts`](https://github.com/Wizard815/F.A.I.T.H/blob/main/server/src/tags.ts) and [`docs/tags.md`](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/tags.md)
