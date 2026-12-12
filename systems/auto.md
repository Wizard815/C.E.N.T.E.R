# A.U.T.O

**Autonomous Upkeep & Troubleshooting Officer.** Wizard's own system auditor,
named after WALL-E's autopilot. It watches every machine Wizard owns (Unraid,
the Hermes box, the Windows PC, a Pi), checks health and performance, and
fixes what it can after Wizard says Yes. Like T.I.T.A.N, but for Wizard alone
and across machines.

- **Repo:** [Wizard815/A.U.T.O](https://github.com/Wizard815/A.U.T.O) (Go)
- **Runs on:** a hub on Unraid (port 8140; one container: the Unraid box's own agent and a Docker gate run inside it) plus `auto-agent` on each other machine; a bootable USB stick for checking a PC
- **Status:** built; stick tested in a VM only; Sophos firewall watch built against fakes, as of 2026-12-12

## What it does: the 95/5 split

1. **Rules** in plain code catch most problems (full disks, failing drives,
   hot GPUs, failed services, pending updates).
2. **Memory** reuses this week's decision for the same problem.
3. **Decision model** (`auto-decide`, small) sees only new problems: ok,
   watch, one listed fix, or escalate.
4. **Chat model** (`auto-chat`, fallback `auto-fallback`) only on escalate:
   reads logs, runs a benchmark, searches Overseer, explains and offers a fix.

## Talks to

| Who | Why | How |
|---|---|---|
| agents | reports and fix jobs | agents dial out to the hub; nothing listens on a machine |
| [Argos](argos.md) | the two models | `/v1` |
| [Overseer](overseer.md) | metrics, findings, fixes, incidents | push only (`/api/ingest`, `/api/timeline`) |
| Hermes Studio | read, look, propose | hub `/mcp`; proposals wait for Yes |
| [T.I.T.A.N](titan.md) | the owners' A.U.T.O tab: machines, looks, fixes, the Yes | run gateway `/v1/runs` with the `titan` key (`AUTO_GATEWAY_KEY_TITAN`); `approve` scope lets an owner answer there |
| [Radio Tower](radio-tower.md) | open problems every 5 minutes, `@auto` answers, fix proposals | run gateway key `radio` (read, run; never approve) |
| Hermes or a script | the same ops | run gateway, its own key ([run gateway](../docs/run-gateway.md)) |
| Docker on Unraid | container health and restarts | through a socket proxy, never the raw socket |
| Sophos firewall (any SFOS, Home edition included) | link, services, licences, tunnels; gateway, IPS/ATP, sign-in and health logs | an agent reads the XML API (read-only user, pinned certificate) and SNMP; the hub takes syslog on port 5140 from listed addresses only. Look-only: no fix ever targets the firewall |

## Rules that matter

- Only Wizard. One account, no roles.
- The agent's own `agent.yaml` list is the wall; no shell.
- Fixes need Wizard's Yes, except ones he ticked as auto for a machine (never
  reboot). Stick machines only look.
- The firewall is look-only. Its logs go to Overseer as `import:sophos` with
  user names as pseudonyms, and never to T.I.T.A.N (which only shows the family
  an Internet card from its own outside check).
- A.U.T.O stays its own app and its own login. T.I.T.A.N's tab only calls it
  through the run gateway; a fix there is a proposal like any other.

## Where to read more

[README](https://github.com/Wizard815/A.U.T.O/blob/main/README.md),
[docs/agents.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/agents.md),
[docs/live-stick.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/live-stick.md),
[docs/plugins.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/plugins.md),
[docs/gateway.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/gateway.md),
[docs/sophos.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/sophos.md)
