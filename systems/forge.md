# UpstreamManager and Forgejo

How code moves: Wizard's forks, their upstreams, and the private Git forge.

- **UpstreamManager** ([Wizard815/UpstreamManager](https://github.com/Wizard815/UpstreamManager)):
  manage upstreams and branches of forks, with an IDE and chat. Port 5001,
  where Hermes Studio's Upstream tab looks. Drives Forgejo through its API.
- **Forgejo:** the private Git forge on Unraid (Wizard runs his own
  container). GitHub repos are pull-mirrored every 8 hours. Plan: app repos
  (Alexandria, Omi, D.A.S.H) become Forgejo-first with push mirrors to
  GitHub and release builds there.
- **Runners:** `forgebot-1` (`ubuntu-latest`, 2 at a time) and `forgebot-2`
  (`gpu`, 1 at a time, P4 and an MI50).
- **Sign-in:** Forgejo has a "Sign in with Authentik" source (`authentik`);
  Authentik group `admin` makes a site admin. Local logins stay.

- **Status:** running, as of 2026-12-03

## Talks to

| Who | Why | How |
|---|---|---|
| Hermes Agent | the `forgejo` skill, runner jobs | `FORGE_URL`, `FORGE_TOKEN` |
| UpstreamManager | repo homes, jobs, webhooks | `UPSTREAM_FORGE_*` |
| [B.M.O](bmo.md) | game smoke tests in CI | its CI script |
| [Overseer](overseer.md) | PR diffs and reviews as training data | opt-in source `forge` |

## Rules that matter

- Same env names everywhere: `FORGE_URL`, `FORGE_TOKEN`, `FORGE_HOSTS`.
- The token is a one-off git header, never in a URL.
- Runner jobs never get the write token; they use a read-only jobs token.
- No runner with Unraid's Docker socket.
- Forgejo reads `.forgejo/workflows`, not `.github/`. Never change the APK
  signing key.

## Where to read more

[Hermes Studio docs/forge.md](https://github.com/Wizard815/hermes-studio/blob/main/docs/forge.md),
[UpstreamManager README](https://github.com/Wizard815/UpstreamManager/blob/main/README.md)
