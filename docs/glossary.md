# Names and words

_As of 2026-12-12._ Wizard names things like ships and crew. Dotted names are
spelled with dots (F.A.I.T.H), but repos lowercase them when cloned
(`t.i.t.a.n`, `a.t.l.a.s`).

## Systems

| Name | Stands for | What it is |
|---|---|---|
| **House tags** | | `[app]`, `#place`, `{time}`, `"event"`, `@assistant`: one tag syntax in every app. [page](tags.md) |
| **Argos** | | the model hub. [page](../systems/argos.md) |
| **Authentik** | | the family login: one account per person, role groups admin/parent/kid-pro/kid-lite. [page](../systems/authentik.md) |
| **Home (quick)** | | Home Assistant's fast voice pipeline: Gemma 4 E2B on the T400. [page](../systems/home-assistant.md) |
| **Argos Builder** | | Argos's profile builder on its own: build launch profiles, export configs to paste. [page](../systems/argos-builder.md) |
| **F.A.I.T.H** | Family Agent for Intelligent Tasks & Help | the family assistant; "she". [page](../systems/faith.md) |
| **L.I.N.K** | Legendary Initiative & Navigation Keeper | FAITH's male counterpart, Wizard's alone. An idea so far. [page](../systems/link.md) |
| **T.I.T.A.N** | Timely Intelligence for Tasks, Answers, and Navigation | status board and help desk for friends and family. [page](../systems/titan.md) |
| **A.U.T.O** | Autonomous Upkeep & Troubleshooting Officer | Wizard's own multi-machine auditor (named after WALL-E's autopilot). [page](../systems/auto.md) |
| **B.M.O** | Button Mashing Operator | Godot game test lab. [page](../systems/bmo.md) |
| **drawtoasset** | | drawing to rigged 3D model with Blender, rated with stars; now Argos Images "From a drawing". [page](../systems/drawtoasset.md) |
| **D.A.S.H** | Direct Agent System Hub | pocket ESP32 touchscreen + phone app; was "PocketAgent". [page](../systems/dash.md) |
| **S.C.R.E.E.N** | System Control Readout for Engine, Environment and Navigation | in-dash truck touchscreen, DASH's brother. [page](../systems/screen.md) |
| **A.T.L.A.S** | Adventure Tech: Link, Archive, Sync | the truck's homelab. A DASH mod too. [page](../systems/atlas.md) |
| **C.E.N.T.E.R** | Central Engine for Networked Tools, Entries & Records | this wiki |
| **Radio Tower** | | the house the assistants work in: rooms (kitchen, server room, office, basement) where FAITH, T.I.T.A.N, A.U.T.O and Overseer post and ask each other. [page](../systems/radio-tower.md) |
| **getmytools** | | tool picker: holds every MCP tool, hands a model only the few it asks for, learns which. [page](../systems/getmytools.md) |
| **Workshop** | | throwaway test containers and agent workspaces for apps, on its own Docker or the Forgejo runners. [page](../systems/workshop.md) |
| **Overseer** | | the homelab's memory and training-data store. [page](../systems/overseer.md) |
| **Pondering Orb** ("the Orb") | | Wizard's personal command center. [page](../systems/orb.md) |
| **the Golem** | | the Orb's built-in assistant |
| **Hermes** | | Hermes Agent (Nous Research, forked) and Hermes Studio (Ekko Studio, forked). [page](../systems/hermes.md) |
| **Studio-cli** | | Wizard's bash-first terminal agent, also a chat agent inside Hermes Studio. Lives in the hermes-studio repo. [page](../systems/studio-cli.md) |
| **Codebox** | | the old Hermes box (an Intel NUC) in the wiki's notes |
| **Arbiter** | | Unmanic plugins repo (Arbiter service + Media Doctor). [page](../systems/arbiter.md) |
| **fan-bridge** | | the `ilofanmonitorgpu` app: GPU temps drive iLO fans. [page](../systems/fan-bridge.md) |
| **ALLGlance** | | calendar, tasks and life events gateway over the GLANCE apps + Vikunja. [page](../systems/allglance.md) |
| **Coinpile** | | friendly Firefly III view with a money agent. [page](../systems/money.md) |
| **Alexandria** | | tabletop RPG app. [page](../systems/alexandria.md) |
| **the wiki** / **LLM will remember this** | | the Obsidian vault. [page](../systems/wiki.md) |
| **Forgejo** / "the forge" | | private Git server on Unraid. [page](../systems/forge.md) |
| **forgebot-1 / forgebot-2** | | Forgejo runners: `ubuntu-latest` and `gpu` |
| **labs** | | stand-in homelab to test FAITH + T.I.T.A.N + Overseer together. [page](../systems/labs.md) |
| **L.A.B** | Live Argos Board | the live benchmark and demo board for the Argos PCs, from labs; once called benchboard (its container and env vars keep that name). [page](../systems/labs.md#lab-live-argos-board) |

## Truck hardware

| Name | What |
|---|---|
| **Big_Mama** | the truck's Raspberry Pi 3B+, the Atlas brain (runs `truckd`) |
| **Lil_Guy** | the "bridge" board (Seeed XIAO ESP32C6, chosen 2026-12-03): the only always-on chip; wakes Big_Mama, runs the fob and timer, talks ESP-NOW to DASH |
| **The_Juice** | the reserve battery |
| **Atlas Lite** | one-Pi edition with fewer mods |
| **Atlas-PAC** | a Pi Zero 2 W backpack edition that takes the truck's 4G when you walk away |
| **truckd** | the Go service on Big_Mama: store, sync, API, GPIO |
| **Truck Share** | copyparty file share on the truck |

## Words used everywhere

| Word | Meaning |
|---|---|
| **household view** | FAITH or the wiki acting for the whole family (shared screen, family chat, unknown voice). Uses household tokens only |
| **person view** | acting for one signed-in person with their own tokens |
| **roles** | FAITH: admin, parent, kid-pro, kid-lite. T.I.T.A.N: friend, family, owner |
| **hive** | the whole lab (FAITH is the bee). The Unraid server is the main hive; other computers join as children. See [hive](hive.md) |
| **child connector** | a small service on another computer that dials home to one app: argos-node, Overseer relay, faith-remote, remote titan-hands, auto-agent |
| **mod** | a plug-in feature: DASH mods, Atlas mods, Alexandria house rules. See [mods](mods.md) |
| **dash-mod v1** | the small JSON frame format DASH mods speak (≤240 bytes) |
| **Argos name / alias** | the model name an app asks for (`faith`, `titan-guard`, `auto-decide`); Wizard picks the real model in Argos |
| **lean mode** | FAITH's short prompt and few tools for small, phone-class models |
| **caveman** | a terse reply style that cuts output tokens a lot |
| **hyft** | how Wizard says `tencent/hy4-flash`, the cheap OpenRouter model used for tests |
| **fakes / fakeworld** | stand-in services used in tests and demos; nothing touches the real house |
| **Run gateway** | the shared `/v1/runs` contract of A.U.T.O, T.I.T.A.N and Overseer (start, follow, poll, stop a run with your own key), modelled on Paperclip's Hermes gateway. [page](run-gateway.md) |
| **Shield** | PolyForm Shield 1.0.0, Wizard's license for own repos |
| **ai_net** | the shared Docker network on Unraid that apps use to reach Argos and each other |
