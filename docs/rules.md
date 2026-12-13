# House rules

_As of 2026-12-03._ These hold across every repo. A repo's own `AGENTS.md`
adds detail and wins for that repo.

## Safety

- **Privacy comes from tokens, not prompts.** Each app decides what a person
  may see by which token it uses: the person's own, or the household's. A shared
  screen or group chat always uses household tokens. Never hand a person's
  token to the household view.
- **No shell for agents that fix things.** T.I.T.A.N, A.U.T.O and titan-hands
  only run named actions from an allowlist, with the target as one argument.
  A new fix means a new named action, checked on both sides.
- **The allowlist is the wall, not the model.** Guard models help, but code
  decides what can run. Guards fail closed.
- **Changing things needs a person's Yes.** Exceptions are small and written
  down: T.I.T.A.N's self-heal (start or restart a listed service, once an
  hour) and A.U.T.O fixes Wizard ticked as auto (never reboot).
- **Docker socket stays in one place.** Only titan-hands (or a socket proxy)
  touches Docker. Test labs (B.M.O, Studio sandboxes) use their own rootless
  Docker, never Unraid's.
- **Agents dial out.** A.U.T.O agents, Argos GPU nodes, remote titan-hands,
  Overseer relays and faith-remote all call home; nothing new listens on a
  remote machine (Argos nodes' model port is the one exception).

## Containers

- **One container per app on Unraid.** Wizard's rule: fewer containers and
  fewer folder permissions to get right. Helpers run inside the app's own
  container. Overseer (with its Postgres), A.U.T.O (with the Unraid agent),
  Orb, FAITH (with the wake words), Milaclone (board and MCP) and B.M.O
  (with its rootless test Docker inside) are one
  container each by default; the older layouts are kept as `*.split*` files.
- **Docker access goes through a gate inside the container**, not a socket
  proxy container. The gate runs as root, holds the socket and lets through
  only the calls that app needs; the app runs as an unprivileged user that
  can't open the socket. Overseer and Orb: reads only. A.U.T.O: reads, logs
  and restart.
- **Kept apart on purpose (Wizard's call, 2026-12-04):** titan-hands (the
  only fixer with the socket), Argos's Postgres, GPU engines Argos starts,
  omi-audio (the speech model on the GPU), anything that runs on another
  machine (A.U.T.O agents, Argos nodes, relays, remote hands, faith-remote),
  and bundles of other people's images (Odysseus, ALLGlance, Forgejo).
- **Networks:** apps join `ai_net` (and `proxynat` when a tunnel needs them).
  No per-app private networks unless a database needs one.

## Data

- **Every model call goes through Argos.** That's how calls get logged for
  Overseer. Apps ask for an Argos name, not a real model.
- **Overseer reads; it never controls.** It pulls from apps or apps push to
  it. Apps never depend on Overseer to work, and Overseer is not a login for
  anyone but Wizard.
- **Training data never carries personal data.** Redaction is on by default;
  money apps are excluded from training.
- **Secrets live in env vars only.** Config names the variable. Store hashes
  of tokens, never the tokens.
- **Local first.** FAITH, Overseer and the wiki call nothing on the internet.
  Cloud models are only for tests (through a spend cap) or an off-by-default
  last resort.

## Chat

- **Mattermost is the chat hub for the whole AI stack.** Wizard talks to the
  AI apps there, and new apps that chat, alert or report join it as their own
  bot (FAITH's bot, Atlas's `atlas` bot) rather than a new chat app. The
  privacy rule still holds: group channels get household tokens, DMs the
  person's own. Alerts that must reach a phone with no Mattermost can also go
  through ntfy or Home Assistant.
- **One tag syntax everywhere** ([House tags](tags.md)): `[[app]]`,
  `#place`, `{time}`, `"event"` next to a time, `@assistant`. Tags are names,
  never orders.

## Code

- Pin dependencies to exact versions at least two weeks old.
- New behaviour gets a test against fakes, security rules especially.
- Go repos: `gofmt -w .` before committing. Test names like `TestTitan_*`.
- Docs in plain, short sentences that say what goes wrong.
- Pushing straight to `main` is fine in Wizard's own repos. **Exception:**
  omi-local takes PRs with merge commits only.
- Keep real IPs, hosts, keys and family names out of public repos.

## Licensing

- Wizard's own repos use **PolyForm Shield 1.0.0** (LICENSE, README section,
  `docs/LICENSING.md`), added with the license kit's `add-shield.sh`.
- Forks keep their upstream license. Repos that import GPL code or have other
  people's commits stay MIT. See [repos](repos.md) for which is which.
