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

- **One container per app on Unraid, where it's safe.** Wizard prefers it:
  fewer containers and fewer folder permissions to get right. Helpers that
  only exist to split a program in two get folded in as an all-in-one option:
  A.U.T.O runs the Unraid agent inside the hub; FAITH, Overseer and Milaclone
  have a `Dockerfile.all-in-one` and an all-in-one compose file.
- **Kept apart on purpose:** Docker socket proxies and titan-hands (the app
  never holds the raw socket), the rootless Docker for test runs (B.M.O,
  Studio), GPU engines Argos starts (their own llama.cpp images), and anything
  that runs on another machine (A.U.T.O agents, Argos nodes, relays, remote
  hands, faith-remote). Bundles of other people's images (Odysseus, ALLGlance,
  Omi, Forgejo) stay as they ship.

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
