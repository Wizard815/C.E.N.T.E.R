# The two-PC homelab today

_As of 2026-12-14._ How the main server and the second PC (`pc2` below) work as
one system right now: what runs where, how code reaches each one, and how the
one family login covers both. The general "add a computer" guide is
[Join the hive](hive.md); this page is the house as it is.

## Who does what

| | Main server (Unraid) | Second PC (`pc2`, Ubuntu) |
|---|---|---|
| Job | production: every app, the data, the login, the reverse proxy and tunnel | test and workspace machine, extra GPUs, child connectors |
| GPUs | 2 MI50s and a P4 | 1 MI50 and a T400 |
| Argos | the hub: routing, scheduler, UI | `argos-node` (ROCm and CUDA) next to its own llama.cpp engines |
| T.I.T.A.N | the board and help desk | a remote `titan-hands` that dials home; a small admin collector |
| Overseer | the database and the Grafana charts | Overseer in relay mode (no database) |
| Workshop | the hub | `workshop-node` |
| A.U.T.O | the hub | `auto-agent` (a system service) |
| Forgejo | the forge and its mirrors of every GitHub repo | runners for CI jobs |
| Authentik | the login, the reverse proxy (NPM), the Cloudflare tunnel | nothing of its own: its apps are reached through the main server |

Nothing on the second PC has a login page of its own for the family. People
only ever sign in on the main server, through [Authentik](../systems/authentik.md).

## How code gets to each PC

```mermaid
flowchart LR
  GH[GitHub main] -->|pull mirror| FJ[Forgejo on the main server]
  GH -->|git fetch| U[main server: app checkouts in appdata]
  FJ -->|git fetch| U
  GH -->|git fetch| P[pc2: build sources in /data/src]
  P -->|docker build| C[pc2 child containers]
  U -->|docker compose build| A[main server apps]
  U -. read-only share .-> P
```

1. **GitHub `main` is the source of truth.** Every change lands there first.
2. **Forgejo mirrors GitHub.** After a push, ask Forgejo to sync (`POST
   /api/v1/repos/Wizard815/<repo>/mirror-sync`) so checkouts that pull from
   Forgejo see it at once.
3. **The main server** builds each app from its checkout in appdata. Several of
   those checkouts carry another session's uncommitted work: fast-forward or
   merge only when the new commits don't touch the same files, never stash or
   reset someone else's changes, and push finished local commits to GitHub so
   both PCs agree.
4. **The second PC** builds its child images from `/data/src/<repo>` and runs
   them from `/data/apps/<name>`. It also sees the main server's appdata as a
   read-only share; that is for reading, never for building.
5. **Rebuild a child only when its own code changed.** A web or login change in
   T.I.T.A.N or Overseer needs no rebuild of `titan-hands` or the relay.

## One login across both

- The second PC's work shows up in the main server's apps (Argos, T.I.T.A.N,
  Overseer, Workshop, A.U.T.O), so the family's Authentik login covers it there.
- Child connectors use their own tokens (node, relay, hands, Workshop and
  A.U.T.O keys). They never use a person's login, and Authentik never sits in
  front of them.
- The house's own apps can trust the login through the reverse proxy's headers
  (see [Authentik](../systems/authentik.md)). That works the same whichever PC
  did the work behind the page.

## Checking both are in step

- Each checkout: `git status -sb` says `main...origin/main` with nothing ahead
  or behind.
- T.I.T.A.N's board shows the second PC's hands and A.U.T.O shows its agent.
- Argos's GPU list shows the second PC's cards as a node.
- Overseer's status shows the relay's last report.

## Known gaps

- The Overseer relay's build source on the second PC has uncommitted local
  work, so it is not kept in step automatically. Commit or drop that work first.
- Argos uses one shared node token for every PC.
