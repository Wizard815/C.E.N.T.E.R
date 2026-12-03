# Money: Coinpile and the Plaid connector

Firefly III is where the money data lives. Two of Wizard's apps sit around it.

- **Coinpile** ([Wizard815/coinpile](https://github.com/Wizard815/coinpile)),
  port 8190: a friendly view of Firefly III (net worth, cards, subscriptions,
  bills, savings), an agent you can ask about your money, a remote control for
  the Plaid connector, and a Trading tab (paper first, loss stops).
- **plaid-firefly-connector** ([Wizard815/plaid-firefly-connector](https://github.com/Wizard815/plaid-firefly-connector)):
  holds the Plaid bank links and forwards approved accounts and transactions
  into Firefly III. Admin page only. Replaced the old Goblin Bank app, and has
  a script to move off Wallos.

- **Status:** running, as of 2026-12-03

## Talks to

| Who | Why | How |
|---|---|---|
| Plaid connector → Firefly III | bank data | Firefly token; every new account starts as "Needs approval" |
| Coinpile → Firefly III, Plaid connector | read money, trigger syncs | tokens |
| Coinpile → [Argos](argos.md) | the money agent | `/v1` |
| [F.A.I.T.H](faith.md) → Coinpile | money questions | token; hidden from kids |
| [Orb](orb.md) | stock picks scorecard | the prediction log lives in the Orb |

## Rules that matter

- **Never training data.** Overseer excludes all money apps by default.
- Trading uses the official Robinhood MCP only.

## Where to read more

The two READMEs above.
