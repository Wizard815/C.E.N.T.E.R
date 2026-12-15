# C.E.N.T.E.R

[![License: PolyForm Shield 1.0.0](https://img.shields.io/badge/license-PolyForm%20Shield%201.0.0-blue)](LICENSE)

**Central Engine for Networked Tools, Entries & Records**

C.E.N.T.E.R is the one place that explains how Wizard's homelab fits together:
what each app is, which repo it lives in, what it talks to, and the rules they
all share. Start here before working on any of the other repos.

It's written for two readers:

- **People** who want the big picture without opening 25 repos.
- **AI chats and agents** that need to learn the whole system fast. Read
  [AGENTS.md](AGENTS.md) first.

## Start here

| Read | When |
|---|---|
| [The whole system on one page](docs/overview.md) | first, always |
| [Names and words](docs/glossary.md) | a name like Big_Mama, L.I.N.K or "hyft" means nothing to you |
| [Who talks to whom](docs/connections.md) | you're changing an API, a token or a network |
| [The LLM setup](docs/llm-setup.md) | which model each app gets, which card it runs on, traps |
| [Ports](docs/ports.md) | you need an app's address or a free port |
| [House rules](docs/rules.md) | before you change any app |
| [The two-PC homelab today](docs/two-pcs.md) | what runs on the main server and the second PC, and how code reaches each |
| [Join the hive](docs/hive.md) | adding a second computer: the child connectors for Argos, Overseer, FAITH, T.I.T.A.N and A.U.T.O |
| [Run gateway](docs/run-gateway.md) | one app or script starting work in A.U.T.O, T.I.T.A.N or Overseer |
| [House tags](docs/tags.md) | writing or reading [plex], #kitchen, {6:30pm} or "dinner" in any app |
| [Mods and plugins](docs/mods.md) | DASH mods, Atlas mods, Hermes plugins and skills, Alexandria house rules |
| [Every repo](docs/repos.md) | which repo, which branch, fork or own, license |
| [Open items](docs/open-items.md) | what isn't built or tested yet |

## One page per system

| Group | Systems |
|---|---|
| Brain (models) | [Argos](systems/argos.md) · [Argos Builder](systems/argos-builder.md) · [L.I.N.K](systems/link.md) · [Model engines](systems/engines.md) |
| Front doors (people talk to these) | [F.A.I.T.H](systems/faith.md) · [T.I.T.A.N](systems/titan.md) · [Pondering Orb](systems/orb.md) · [Omi](systems/omi.md) |
| Memory | [Overseer](systems/overseer.md) · [The wiki (LLM will remember this)](systems/wiki.md) |
| Assistants together | [Radio Tower](systems/radio-tower.md) |
| Upkeep | [A.U.T.O](systems/auto.md) · [Fan bridge](systems/fan-bridge.md) · [Arbiter](systems/arbiter.md) |
| Work and code | [Hermes (Agent + Studio)](systems/hermes.md) · [Studio-cli](systems/studio-cli.md) · [UpstreamManager and Forgejo](systems/forge.md) · [B.M.O](systems/bmo.md) · [Workshop](systems/workshop.md) · [getmytools](systems/getmytools.md) · [drawtoasset](systems/drawtoasset.md) · [labs](systems/labs.md) · [Other tools](systems/other-tools.md) |
| Devices and the truck | [D.A.S.H](systems/dash.md) · [S.C.R.E.E.N](systems/screen.md) · [A.T.L.A.S](systems/atlas.md) |
| Home life | [ALLGlance](systems/allglance.md) · [Money (Coinpile + Plaid connector)](systems/money.md) · [Alexandria](systems/alexandria.md) · [Home Assistant](systems/home-assistant.md) · [Home apps](systems/home-apps.md) |
| Login | [Authentik](systems/authentik.md) |

## The shape of it in one picture

```mermaid
flowchart LR
  subgraph People
    fam[Family and friends]
    wiz[Wizard]
  end
  subgraph Devices
    dash[D.A.S.H]
    screen[S.C.R.E.E.N]
    omi[Omi]
    atlas[A.T.L.A.S truck]
  end
  subgraph Front[Front doors]
    faith[F.A.I.T.H]
    titan[T.I.T.A.N]
    orb[Pondering Orb]
    studio[Hermes Studio]
  end
  argos[(Argos model hub)]
  overseer[(Overseer memory)]
  wiki[(Wiki vault)]
  ha[Home Assistant]

  fam --> faith & titan
  wiz --> orb & studio & faith
  dash --> faith & atlas & titan
  screen --> atlas
  omi --> argos
  faith & titan & orb & studio --> argos
  faith --> ha & wiki
  atlas -. syncs home .-> overseer
  argos & faith & titan & ha -. read by .-> overseer
```

Solid lines are calls; dotted lines are data Overseer collects. The full map is
in [docs/connections.md](docs/connections.md).

## Keeping it true

This wiki is only useful if it matches the code. When a repo changes how it
connects, update the page here in the same sitting. Every page says when it was
last checked. See [AGENTS.md](AGENTS.md#updating-the-wiki).

**This repo is public.** No IP addresses, hostnames that resolve, tokens,
passwords, family members' names or anything else private. Use placeholders
like `<unraid-ip>`.

## License

C.E.N.T.E.R is source-available under the
[PolyForm Shield License 1.0.0](LICENSE). You can read, run, change and share
it for free, including at work. You can't sell it or offer it as a competing
product or hosted service without permission: open an issue titled
"License request" to ask. [docs/LICENSING.md](docs/LICENSING.md) explains it
in plain English.
