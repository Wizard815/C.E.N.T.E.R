# Authentik (the family login)

One account per person for the whole house. Authentik says who someone is and
which role group they are in; the apps either sign people in through it or sit
behind it. Off-the-shelf.

- **Repo:** none on GitHub. A local repo on Unraid (`appdata/authentik/src`)
  holds the compose file, the setup script and the notes.
- **Runs on:** Unraid, containers `authentik-server`, `authentik-worker`,
  `authentik-postgresql` (port 9000; outside through the reverse proxy and the
  tunnel as `auth.*`)
- **Status:** built and running, as of 2026-12-14. Phases 0-2 done, Cloudflare
  Access signs in with Authentik, and the house's own apps accept the login (phase 3).

## What it does

- **Role groups:** `admin`, `parent`, `kid-pro`, `kid-lite`. Same names as
  FAITH's roles. FAITH is the roster of people, not the login.
- **Four ways an app uses it:**

  | Way | Apps | Who may use them |
  |---|---|---|
  | "Sign in with Authentik" button (OIDC) | Immich, Mealie, Forgejo, Overseer's Grafana, Mattermost (Team Edition, through its GitLab setting), Homebox, Audiobookshelf | per app: family groups; Grafana admin + parent; Forgejo and Homebox not `kid-lite` |
  | Authentik as the proxy | Pondering Orb | admin |
  | Login method in Cloudflare Access (OIDC, `groups` claim) | every public admin route (Access policy "Admin" accepts Authentik group `admin`; the old email rule stays as backup) | admin |
  | Forward auth at the reverse proxy (one cookie for the whole domain) | code-server, Guacamole, Syncthing, the Unraid UI, Argos UI, n8n, copyparty, Tachidesk, L.A.B, Radio Tower, Odysseus, Spotiarr, Milaclone | admin |

- **Bypass paths:** forward-auth hosts let APIs through without the login, so
  phone apps and service calls keep working: Argos `/v1/` and `/api/` (Argos
  checks its own keys), n8n webhooks, forms and MCP, copyparty `/share/`,
  Radio Tower and Odysseus `/api/` (their own logins).
- **Break-glass:** every app keeps one local admin login, so an Authentik
  outage never locks anyone out.
- **Secrets:** client ids and secrets in the devtools keys folder; people's
  passwords in an encrypted vault there.

- **Public routes** (Cloudflare tunnel), as of 2026-12-14:

  | Gate | Routes |
  |---|---|
  | Cloudflare Access (Authentik button), admins only | model hub UI, remote desktop, file sync UI, Unraid UI, board, Odysseus, Hermes Studio, code-server, Spotiarr |
  | Also the Authentik gate at the reverse proxy | code-server, Spotiarr |
  | The app's own login | Vaultwarden, AMP, Home Assistant, Immich, Seerr, Obsidian LiveSync, LegendKeeper MCP, Alexandria, copyparty |
  | Token on every data call | Omi audio |

  The Kanka MCP server was open with no key and is now switched off.

- **The house's own apps** accept the login through the reverse proxy's
  headers (`X-authentik-*` plus a shared secret, `X-Authentik-Gate`). Each one
  is off until its `*_AUTHENTIK_GATE_SECRET` is set:

  | App | Address behind the gate | Who | What the login becomes |
  |---|---|---|---|
  | F.A.I.T.H | `faith.*` (home network) | the family | the person's own FAITH session (`authentik:` in people, else the id); FAITH's role stays and the Authentik group must be at least that; paired screens keep PINs |
  | T.I.T.A.N | `titan.*` (home network) | the family | an existing T.I.T.A.N account (`TITAN_AUTHENTIK_USERS`); its role stays |
  | ALLGlance | `glance.*` (home network) | the family | the scope of that person's `alg_` token (`--authentik`) |
  | Coinpile | the money address | admin, parent | the person who linked Firefly III, by email; never kids |
  | Overseer | `overseer.*` (home network) | admin | admin on the page, no pasted token |
  | Radio Tower | the radio address | admin | Wizard's session |
  | Alexandria | none yet (players without Authentik use it) | | code ready, switched off |
  | Argos | the gated UI | admin | nothing to change: its keys guard `/v1` and `/api` |
  | Omi (phone app) | its own server address | the person with a local Omi account | the app's username/password screen also takes the Authentik password; the server checks it against Authentik's login flow (no app update; MFA would break it) |

  Nobody is created by a login: each app's own people list still decides who
  exists. The secret lives only in the reverse proxy and each app's env.

## Talks to

| System | Why | How |
|---|---|---|
| Reverse proxy (NPM) | forward auth on gated hosts | `auth_request` to the embedded outpost; a managed block in each host's advanced config |
| Cloudflare tunnel | the login from outside the house | public hostname `auth.*` → `authentik-server:9000`. Tunnel routes for gated apps must go to NPM, not straight to the container, or they skip the login |
| The OIDC apps above | sign-in | OIDC, issuer `/application/o/<app>/` |
| Home Assistant | login alerts to Wizard's phone; up/down tile | webhook (local only) from a notification rule for the `admin` group: failed and suspicious sign-ins |
| T.I.T.A.N | health check `authentik` | HTTP `/-/health/live/` |
| The second PC | nothing directly: its work shows up in the main server's apps | see [The two-PC homelab](../docs/two-pcs.md) |
| FAITH, Home Assistant, wiki, ALLGlance, Coinpile | roster | `roster/sync.sh` is a read-only report of who is missing where; adding a person stays a manual step |

## Rules that matter

- Never put a login in front of: Home Assistant, Vaultwarden, Obsidian
  LiveSync, the MCP servers, the Plaid gateway, Plex, Seerr, Hermes, or
  personal sites. Their phone apps, API callers or own accounts would break.
- A tunnel route that points straight at a container skips every gate.
- The forward-auth app is admin only. Family-facing apps (FAITH, ALLGlance,
  Coinpile) need their own Authentik app with the family groups before they get
  a gate, or family members are locked out.
- Apps that trust `X-authentik-*` headers must check that the request came
  from the reverse proxy (phase 3 plan). The proxy overwrites those headers on
  gated paths and strips them on bypass paths.
- Vikunja's OIDC stays off: it would create users ALLGlance doesn't know.

## Traps that already bit

- **No grant types.** Authentik 2026.11 creates OAuth2 providers made through
  its API with an empty grant-type list, and then *every* sign-in fails
  ("Invalid grant_type for provider"). Set `authorization_code` and
  `refresh_token`. The setup script does this now.
- **Big headers.** The reverse proxy host for the login needs larger proxy
  buffers, or a long OAuth state (Cloudflare Access) gives a 502 "upstream
  sent too big header".
- **Issuer slash.** Some apps (Homebox) compare the issuer exactly: it ends in
  `/application/o/<app>/`, with the trailing slash.
- **Proxy-provider lookups.** The API ignores `?name=` on proxy providers; look
  them up with `name__iexact`.
- **Tunnel skips the proxy.** A tunnel route straight to a container skips
  every reverse-proxy gate. Gate it in Cloudflare Access or route it to the
  reverse proxy.

## Where to read more

- The Authentik repo's `README.md` (layout, apps, rollback) and
  `docs/phase3-header-login.md` (how F.A.I.T.H, T.I.T.A.N, Overseer, ALLGlance,
  Coinpile, Radio Tower and Alexandria could trust the login). Both are on
  Unraid, not GitHub.
- [Who talks to whom](../docs/connections.md#login-authentik)
