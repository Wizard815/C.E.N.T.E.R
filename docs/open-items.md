# Open items

_As of 2026-12-03._ What's built but not merged, built but not run on the
real hardware, or not built. Check the repo before acting on a row: this list
goes stale fast.

## Open PRs that other things depend on

| PR | What | Blocks |
|---|---|---|
| [F.A.I.T.H #1](https://github.com/Wizard815/F.A.I.T.H/pull/1) | family projects (a project per person, Family, Parents) | DASH's Projects tab, handoffs |
| [T.I.T.A.N #1](https://github.com/Wizard815/T.I.T.A.N/pull/1) | read-only glance for DASH | the DASH TITAN mod |
| [D.A.S.H #1](https://github.com/Wizard815/D.A.S.H/pull/1) → [#2](https://github.com/Wizard815/D.A.S.H/pull/2) → [#4](https://github.com/Wizard815/D.A.S.H/pull/4) | projects screen → the whole mod system → offline truck brain | every DASH mod, the phone app |

## Built, never run for real

- **D.A.S.H, A.T.L.A.S, Lil_Guy:** nothing flashed or run on hardware;
  `truckd` itself is still mostly unwritten. The phone app has never run on a
  phone.
- **Argos GPU nodes, remote titan-hands, Overseer relay, faith-remote:**
  tested with fakes only, never on the real second PC.
- **B.M.O:** rootless Docker sidecar and the Unraid deploy untested; GPU runs
  on hold (CPU only, so it doesn't hog power).
- **A.U.T.O:** USB stick booted only in QEMU; Secure Boot must be off; macOS
  and Windows service logs not done.
- **Homebox and Immich in FAITH:** not tested against Wizard's real instances.
- **Hermes Studio Unraid image:** tested on the upstream image, not the fork.
- **Radio Tower:** tested against fakes only. Not deployed; no keys, hook, Mattermost channels or Argos name `radio` set up yet. T.I.T.A.N proposals from it, Overseer's pull collector, Orb and Atlas desks are not built.

## Overseer capture gaps

- Argos must have `store.captures.enabled: true` and a `store.path`, or
  prompts and answers are lost on restart. Set `skipEmbeddings: true` too.
- Hermes doesn't write trajectories from chats (`save_trajectories` isn't a
  config key); Overseer needs `state.db` or a patch instead.
- Some collector URLs and tokens on the real box are still guesses.
- No base model or training GPU picked yet (MI50 + Unsloth unverified).

## Not built yet

- **L.I.N.K:** only a name and idea.
- **S.C.R.E.E.N:** an idea in A.T.L.A.S docs; no repo.
- **T.I.T.A.N:** owner network page, Studio link, wiki incident notes,
  passkeys, backups before fixes.
- **One family roster** shared by FAITH, the wiki and ALLGlance; a
  per-person events calendar.
- **DASH gateway:** built in D.A.S.H `gateway/` but not deployed; Wizard's
  current container still has to be swapped for it. T.I.T.A.N's
  `/api/glance` waits on T.I.T.A.N PR #1.
- **Omi:** rebuilt as new code (omi-local PR #40). Open: phone app untested, SD card sync waits on the pendant's firmware version, no Radio Tower desk, Overseer/FAITH/D.A.S.H move to the new API. The old fork's encryption key item ends with it.
- **Argos:** the activity table grows forever when persistent.
