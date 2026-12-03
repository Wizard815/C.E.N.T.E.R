# A.U.T.O

**Autonomous Upkeep & Troubleshooting Officer.** Wizard's own system auditor,
named after WALL-E's autopilot. It watches every machine Wizard owns (Unraid,
the Hermes box, the Windows PC, a Pi), checks health and performance, and
fixes what it can after Wizard says Yes. Like T.I.T.A.N, but for Wizard alone
and across machines.

- **Repo:** [Wizard815/A.U.T.O](https://github.com/Wizard815/A.U.T.O) (Go)
- **Runs on:** a hub on Unraid (port 8140; the Unraid box's own agent runs inside that container, next to a Docker socket proxy) plus `auto-agent` on each other machine; a bootable USB stick for checking a PC
- **Status:** built; stick tested in a VM only, as of 2026-12-03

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
| Docker on Unraid | container health and restarts | through a socket proxy, never the raw socket |

## Rules that matter

- Only Wizard. One account, no roles.
- The agent's own `agent.yaml` list is the wall; no shell.
- Fixes need Wizard's Yes, except ones he ticked as auto for a machine (never
  reboot). Stick machines only look.

## Where to read more

[README](https://github.com/Wizard815/A.U.T.O/blob/main/README.md),
[docs/agents.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/agents.md),
[docs/live-stick.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/live-stick.md),
[docs/plugins.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/plugins.md)
