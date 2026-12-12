# Run gateway

A.U.T.O, T.I.T.A.N and Overseer share one small HTTP contract,
`run-gateway/1`, for "start something and follow it". Any caller (another
app, Hermes, a script) gets its own bearer key and can start a run, stream
its events, poll it, stop it, and, if allowed, answer its Yes.

It is modelled on the `/v1/runs` API of the Hermes gateway that
[Paperclip](https://github.com/paperclipai/paperclip) uses (MIT). Only the
shape was taken. Paperclip itself is not part of the stack.

- **Spec:** [docs/gateway.md](https://github.com/Wizard815/A.U.T.O/blob/main/docs/gateway.md)
  (the same file in all three repos)
- **Code:** `internal/gateway` (server and Go client), copied unchanged into
  each app. Keep the copies identical.
- **Status:** built and tested against fakes, as of 2026-12-04. Not tried on
  the real Unraid yet.

## Who offers what

| App | Ops | What waits for a Yes |
|---|---|---|
| [A.U.T.O](../systems/auto.md) | `fleet`, `problems`, `machine`, `history`, `look`, `fix` | `fix` is a proposal; Wizard's Yes on A.U.T.O's page, or from a key with `approve` |
| [T.I.T.A.N](../systems/titan.md) | `board`, `problems`, `check`, `fix` | `fix` (only offered to keys with `approve`), checked again through T.I.T.A.N's own `Decide` |
| [Overseer](../systems/overseer.md) | `status`, `readiness`, `search`, `embed` | nothing; search and embed run as a `lookup` caller |

## Who calls whom today

```mermaid
flowchart LR
  titan[T.I.T.A.N owners' A.U.T.O tab] -->|titan key, approve| auto[A.U.T.O hub]
  hermes[Hermes or a script] -.->|own key| auto
  hermes -.->|own key| titan2[T.I.T.A.N]
  hermes -.->|own key| ov[Overseer]
  radio[Radio Tower] -.->|radio key, read| titan2 & ov
  radio -.->|radio key, read+run| auto
```

## Rules

- The gateway adds no powers. Every op is on the app's own list, and every
  run still goes through that app's allowlist and Yes rules.
- One key per caller, from env vars (`<APP>_GATEWAY_KEY_<CALLER>`), with
  scopes `read`, `run`, `approve`. No keys: no `/v1` routes at all.
- A caller only sees its own runs.
- `approve` is a person's Yes. Give it only to a caller that asks a person
  first and sends their name (T.I.T.A.N's tab sends the signed-in owner).

## What goes wrong

- Runs live in memory. After a restart, old run ids are gone and unfinished
  runs ended as `interrupted`. The apps' own records stay.
- Stopping a waiting fix takes the offer back. Stopping after the Yes
  doesn't undo a fix that already ran.
- Behind a proxy, turn off buffering for `/v1/runs/*/events` or events
  arrive in bursts.
