# Alexandria

One app for the whole tabletop RPG table (built around 5e). The Game Master
runs the world, players carry their part on a phone, and a local AI helps both
sides without leaking secrets. Has its own desktop app with a live
transcription overlay.

- **Repo:** [Wizard815/alexandria](https://github.com/Wizard815/alexandria)
- **Runs on:** Unraid (its own Caddy on 80/443; app on 8090 inside)
- **Status:** BetaV1.5, as of 2026-12-03

## What it does

Table view, compendium of every enabled book plus homebrew, live
transcription, combat and initiative from phones, story events as blocks,
session recaps, and house rules as mods (see [mods](../docs/mods.md#alexandria-house-rules)).

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) | local models | `/v1` |
| Foundry, Owlbear, Roll20, Discord | table tools | see its docs |

## Where to read more

[docs/GUIDES.md](https://github.com/Wizard815/alexandria/blob/main/docs/GUIDES.md),
[docs/MODELS.md](https://github.com/Wizard815/alexandria/blob/main/docs/MODELS.md),
[docs/CONNECTORS.md](https://github.com/Wizard815/alexandria/blob/main/docs/CONNECTORS.md)
