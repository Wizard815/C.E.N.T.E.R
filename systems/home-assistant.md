# Home Assistant

The house's hands and the homelab's wall display: lights, locks, Zigbee
sensors, voice, family dashboards, and an admin "Homelab" dashboard that shows
the whole stack. Off-the-shelf (HAOS). Wizard's apps plug into it.

- **Repo:** none (HAOS). Config is in the VM's `/config`. Build scripts and
  backups live on the Unraid share under `HomeLab/HomeAssistant/`.
- **Runs on:** Unraid, a HAOS VM named `HA` (port 8123; outside through the
  reverse proxy)
- **Status:** built and running, as of 2026-12-19

## What it does

- **House:** Zigbee through a SONOFF dongle passed into the VM (ZHA). MQTT
  through the Mosquitto add-on, waiting for A.T.L.A.S.
- **Voice:** two Assist pipelines. Both try HA's own intents first.

  | Pipeline | Speech to text | Brain | Text to speech | Wake word |
  |---|---|---|---|---|
  | **FAITH** (default) | `stt.faith` (FAITH Wyoming → Argos `whisper-1`, Cohere 2B) | `conversation.faith` | `tts.faith` (Kokoro `af_heart`) | `hey_faith` (FAITH's wake server) |
  | **Home (quick)** | `stt.faith` | `conversation.gemma_quick`: Gemma 4 E2B on the T400 through Argos | `tts.faith` | |

  Piper is installed as a backup voice.
- **Packages** in `/config/packages/`, one per source. All of them are reads
  (REST sensors) except the scripts.

  | Package | What it adds |
  |---|---|
  | `homelab.yaml` | T.I.T.A.N status (`binary_sensor.stack_*`, one per T.I.T.A.N check), "down" counts per group (AI and agents, home apps, media, network and infra), A.U.T.O glance, Argos GPUs and loaded models, Overseer status, Arbiter |
  | `unraid.yaml` | Unraid Management Agent: system, array, disks, Docker, VMs, GPUs, notifications |
  | `coinpile.yaml` | Coinpile summary (12 sensors), alerts, bills |
  | `allglance.yaml` | today, tasks, chores, milestones; scripts `allglance_add_task` and `allglance_done_task` |
  | `alerts.yaml` | `script.homelab_alert` → Wizard's phone, plus 8 automations: stack down/up, machines, storage, heat, money, Unraid alerts, FAITH, backups. Each has a toggle on the Homelab Server view |
| `authentik.yaml` | `binary_sensor.authentik` (the family login up or down). Login alerts arrive by webhook from [Authentik](authentik.md) (failed or suspicious sign-ins) into `automation.authentik_login_alert` → `script.homelab_alert`, at most one per 5 minutes |

- **Dashboards:**

  | Dashboard | Who | Views |
  |---|---|---|
  | Home (default) | family | Home, Money, Food, Links, Family, plus one view per person |
  | `faith-family` | family, kitchen kiosk | Home, Calendar, Today; FAITH status for admin |
  | `home-lab` | admin only | Status, Server, AI, Open |

  They're built by a script (`dash.py`) and saved over the websocket. Re-run
  the script; don't hand-edit them in the UI.
- **Backups:** daily at 04:30, 7 kept, on the VM and on an NFS share,
  encrypted. The key is kept outside HA.

## Talks to

| Who | Why | How |
|---|---|---|
| [F.A.I.T.H](faith.md) | HA is her hands; she's HA's voice and chat agent | FAITH integration (custom component, patched for HA 2026.12); HA token per FAITH view; Wyoming STT and wake word; only calendars listed in `connectors.homeassistant.calendars` |
| [Argos](argos.md) | the quick Gemma agent | core `llama_cpp` integration, `/v1` on the LAN port, HA's own Argos key |
| [T.I.T.A.N](titan.md) | deep checks; house services | own HA user (non-admin, local only) with a long-lived token |
| [Overseer](overseer.md) | history and deep checks | read token |
| [Hermes](hermes.md) | house tools for the agent | own HA user and token. No events reach the agent: the plugin has no watchers |
| [T.I.T.A.N](titan.md), A.U.T.O, Overseer, Argos, Arbiter, Unraid agent | sensors on the dashboards | REST, read keys in `secrets.yaml` |
| [Money](money.md) | Coinpile sensors | read-only Coinpile token |
| [ALLGlance](allglance.md) | family day, tasks, chores; Household and Family calendars for the kiosks | household token; events over CalDAV `/caldav` with the `ha` token (planned, PR 2); to-do CalDAV waits on a Vikunja token |
| [D.A.S.H](dash.md) | HA mod: chosen entities | token; toggles off by default |
| [A.T.L.A.S](atlas.md) | truck live state | MQTT discovery (needs its own MQTT login) |
| Mealie | shopping list | `todo` entity aliased "Shopping list" |

## Rules that matter

- **One HA user per app**, non-admin and local only, each with its own token.
  Never hand an app the admin token.
- **Secrets only in `secrets.yaml`**, never in packages or dashboards.
- **Assist only sees exposed entities** (about 30: weather, people,
  calendars, ALLGlance, Coinpile, stack-down sensors, array, parity). Expose
  more on purpose. Don't expose locks or alarms to the quick model.
- The kitchen kiosk and shared screens use household views, never a
  person's.
- No SSH into the VM. Admin work goes through the QEMU guest agent or the API
  with a token. Big command lines over the guest agent fail, so push files
  instead.
- Temperatures show in °F.
- Back up before a change: `<file>.bak-YYYYMMDD-<why>` in `/config`.

## What goes wrong

- **The quick Gemma takes 9 to 13 s an answer.** HA's prompt with all the
  exposed entities is large, and the T400 reads it at about 345 tok/s. The
  first question after an hour idle adds about 5 s to load. Fewer exposed
  entities make it faster.
- **11 T.I.T.A.N checks read "down"** because they still use old web names.
  Fix them in T.I.T.A.N, not in HA.
- **The FAITH integration is patched locally** for HA 2026.12. A FAITH update
  can undo the patch, so check `custom_components/faith` after each update.
- Not done yet: the Money dashboard cards, the Vikunja CalDAV token (Wizard
  has to make it), per-person FAITH views for family members not in
  `faith.yaml` people (they get the household view), and the D.A.S.H mod
  (no hardware).

## Where to read more

- [The homelab LLM setup](../docs/llm-setup.md): why Gemma 4 E2B, and the
  other models HA can reach
- [F.A.I.T.H](faith.md): her HA connector and views
- [Who talks to whom](../docs/connections.md)
