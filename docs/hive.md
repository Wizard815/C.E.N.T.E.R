# Join the hive: adding another computer

For the house as it is today (main server plus one second PC), see
[The two-PC homelab today](two-pcs.md).

_As of 2026-12-13._ FAITH is the bee, so the lab is the **hive**. The Unraid
server is the main hive. Any other computer (a second PC with a GPU, the
Hermes box, an office PC with a printer) joins as a **child**: it runs a
small connector for each app it helps, and that connector **calls home**.

One pattern, six apps:

- The child **dials out** to the main app. Nothing on the child needs an open
  port (Argos's model port is the one exception).
- The main app stays **the one place that decides**. The child only carries
  out what the main one asks, from its own list.
- Each connector has **its own token**, made on the main app and named after
  the child. It can only do the connector's job (it can't log in, search or
  read anything else).
- A child that goes quiet is marked offline after a short time, and the main
  one carries on without it.

```mermaid
flowchart LR
  subgraph main[Main hive: Unraid]
    argos[Argos]
    overseer[Overseer]
    faith[F.A.I.T.H]
    titan[T.I.T.A.N]
    auto[A.U.T.O hub]
    shop[Workshop]
  end
  subgraph pc2[Child: pc2]
    node[argos-node + llama.cpp]
    relay[Overseer relay]
    remote[faith-remote + its MCP servers]
    hands[titan-hands, remote]
    agent[auto-agent]
    wnode[workshop-node]
  end
  node -- heartbeat every 5 s --> argos
  argos -- model traffic, port 8089 --> node
  relay -- records, spool --> overseer
  remote -- long poll for tool calls --> faith
  hands -- long poll for jobs --> titan
  agent -- reports, jobs --> auto
  wnode -- long poll for runs, logs, /work/out --> shop
```

## Pick a name first

Use one short name for the child everywhere, for example `pc2`. It becomes
the Argos node name, the Overseer relay token name (records show up as
`docker@pc2`), the FAITH connector id (tools named `pc2_printer_...`) and the
T.I.T.A.N host. Add a row to the [overview's machine table](overview.md#the-machines)
when it joins.

## The connectors

| App | Child runs | What the child gives | Token, made on the main app | Guide |
|---|---|---|---|---|
| **Argos** | `argos-node` next to its own llama.cpp | its GPUs and model files join Argos's pool as `pc2:0`, `pc2:1`... | `ARGOS_NODE_TOKEN` (one shared token today) | [Argos: GPU nodes](https://github.com/Wizard815/argos/blob/main/docs/kb/guides/routing/gpu-nodes.md) |
| **Overseer** | Overseer in relay mode (no database, no port) | its Docker, Hermes folder or second Argos, sent home; read-only "looks" at containers and logs | `overseer token add pc2 relay` | [Overseer: relays](https://github.com/Wizard815/overseer/blob/main/docs/relay.md) (private repo) |
| **F.A.I.T.H** | `faith-remote` with that PC's MCP servers | its tools (printer, scans, a local app) as one more FAITH connector | `FAITH_REMOTE_LINK_PC2` (link) + per-view tokens `PC2_TOKEN_<ID>` | [FAITH: remote](https://github.com/Wizard815/F.A.I.T.H/blob/main/docs/remote.md) |
| **T.I.T.A.N** | a remote `titan-hands` | named fixes on that PC's containers | `hands.remotes` entry with `TITAN_HANDS_PC2_TOKEN` | [T.I.T.A.N: another PC](https://github.com/Wizard815/T.I.T.A.N/blob/main/docs/connect.md#5-another-pc) |
| **Workshop** | `workshop-node` (the Workshop image in node mode, its own rootless Docker) | its CPUs, RAM and GPUs for throwaway jobs and workspaces; runs go where there's most room, or to the PC a request names | `WORKSHOP_NODEKEY_PC2` on the hub, the same key as `WORKSHOP_NODE_KEY` on the PC | [Workshop: nodes](https://github.com/Wizard815/workshop/blob/main/docs/nodes.md) |
| **A.U.T.O** | `auto-agent` | health checks, a daily benchmark, fixes from its own list | one-day join code from the hub's **Add a machine** page | [A.U.T.O: agents](https://github.com/Wizard815/A.U.T.O/blob/main/docs/agents.md) |

You don't need all six. A GPU box needs Argos (and Overseer and A.U.T.O to
watch it). A PC with a printer needs faith-remote.

## Add a second computer, step by step

1. **Name it** (`pc2`) and give it a fixed LAN address.
2. **A.U.T.O first,** so you can see it's healthy: make a join code on the
   hub and run the install line on the PC.
3. **Argos**, if it has GPUs: set `ARGOS_NODE_TOKEN` on the main Argos, run
   `docker/node` on the PC with the same token and an
   `ARGOS_NODE_ADVERTISE` address the main Argos can reach, then run
   `argos-node check`. Give models a machine list (`["local", "pc2"]`) in the
   pool config or on **Servers → GPU nodes**.
4. **Overseer**: make a relay token named `pc2`, run `deploy/relay` on the
   PC, check `docker logs overseer-relay`.
5. **FAITH**, if the PC has tools people should use: add a `type: remote`
   connector with id `pc2`, its tokens in FAITH's `.env`, `remote.yaml` on
   the PC listing servers and which view gets which tool, then
   `faith doctor`.
6. **T.I.T.A.N**, if friends or family should be able to restart something
   there: add `hands.remotes: [{name: pc2, token_env: TITAN_HANDS_PC2_TOKEN}]`
   on titan, run `deploy/remote-hands` on the PC with `TITAN_HOME`, the same
   token and `TITAN_HANDS_CONTAINERS`, then give that PC's services
   `host: pc2`. `GET /api/owner/hands` shows whether it's online.
7. **Workshop**, if the PC should take test jobs: set
   `WORKSHOP_NODEKEY_PC2` on the hub, run `deploy/node` on the PC with
   `WORKSHOP_HUB_URL`, `WORKSHOP_NODE_NAME=pc2` and the same key, and say
   how much it lends (`WORKSHOP_TOTAL_CPUS`, `WORKSHOP_TOTAL_MEMORY_MB`).
   It shows under the budget bar on Workshop's page and in `GET /api/nodes`.
8. Update C.E.N.T.E.R: the machine table, [ports](ports.md) and
   [connections](connections.md).

## Rules that hold on every child

- **Dial out only.** Don't open ports on the child for these connectors.
  Argos's node port (8089) is the one exception, and it stays on the LAN.
- **The child's own list is the wall.** faith-remote offers only tools named
  in both its server list and the view's list; titan-hands and auto-agent run
  only their own named actions. No shell.
- **Privacy still comes from tokens.** faith-remote calls carry the asking
  view's own token. Kids' rules and money rules still hold.
- **Training data rules follow the records.** `coinpile@pc2` is treated like
  `coinpile`. `*@pc2` in `OVERSEER_TRAIN_EXCLUDE` leaves out a whole PC.
- **Treat tokens like passwords.** The Argos node token lets its holder start
  `llama-server` with any flags on the node.

## What goes wrong

- **It never shows up:** almost always a token mismatch or the child can't
  reach the main app's address. Each connector has a `check` command or a log
  line that says which. See the guides above.
- **It shows up but isn't used:** Argos needs the model's machine list to
  name the node and the node to have the `.gguf` file; FAITH needs a token
  for that person and the tool on both lists.
- **It drops off:** Argos waits 20 s, FAITH, T.I.T.A.N and Workshop 45 s, an Overseer look 90 s.
  An Overseer relay keeps a spool while home is down and loses nothing.
  Argos stops models on a node that went quiet, so their next request runs
  on the next machine in their list; a lost node doesn't count as the model
  crashing. When the node is back, idle models that prefer it move back.

## Known gaps

- All five were tested on a two-machine stand-in, never on the real second
  PC: the labs repo's hive (`lab/hive.sh`, 11 ten-minute rounds on
  2026-12-03/04, real small models on the CPU, pretend GPUs). See
  [the run notes](https://github.com/Wizard815/labs/blob/main/notes/2026-12-04-hive.md).
- Argos uses one shared node token; per-node tokens are an open question.
- Found containers (Docker discovery) on remote hands weren't built.
