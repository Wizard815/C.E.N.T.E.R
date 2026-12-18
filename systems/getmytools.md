# getmytools

A tool picker that sits between a working model and the house's big MCP
toolbox. The model holds three tools (`get_tool`, `use_tool`, `put_back`)
and asks in plain words. A small decision model hands over the one to three
tools that fit, and learns over time which ones those are.

- **Repo:** [Wizard815/getmytools](https://github.com/Wizard815/getmytools) (Go)
- **Runs on:** planned for Unraid, one container, port 8185, on `ai_net`
- **Status:** built and tested with fakes and real models on OpenRouter, not deployed, as of 2026-12-18

## What it does

- **Holds the whole toolbox.** It reads every listed MCP server (HTTP or a
  local command) and names each tool `<server>__<tool>`.
- **Hands over on request.** `get_tool {want, on}` ranks tools by words,
  meaning (optional embeddings) and memory. Then a small model picks from
  the whole toolbox (up to 400 tools; past that, the 12 closest), grouped by app under each
  server's `about` line, then takes a second look at its pick. Handed
  tools show in the chat's tool list (`list_changed`), and `use_tool` always
  reaches them.
- **Learns.** In a chat, it knows the earlier asks and what the chat holds.
  Globally, it learns which words led to which tools, which tools go
  together, and which get handed over and never used. Each harness gets a
  starter kit of the tools it uses in most chats. `picks.jsonl` logs every
  pick for a later fine-tune.
- **Test (2026-12-15)**, 99 tools and 20 asks: words alone got 6/20 right. A
  model that sees the whole toolbox got 19/20 (Gemma 4 26B) and 20/20
  (Qwen 4 35B), at about 1.1 tools per ask.
- **House test (2026-12-18)**, 303 real tools from nine apps, on new asks:
  Gemma 4 26B-A4B 97%, gpt-oss-20b 93%, Gemma 3 12B 88%. Use a 26B-A4B
  class model; a 12B is not enough. See
  [docs/house-test.md](https://github.com/Wizard815/getmytools/blob/main/docs/house-test.md).

## Talks to

| Who | Why | How |
|---|---|---|
| Harnesses (Hermes Studio, Studio-cli, Claude Code, apps) | ask for and call tools | `/mcp` or `/api`, one key each `GMT_KEY_<NAME>`, allow list `GMT_ALLOW_<NAME>`; or `getmytools stdio` |
| [Argos](argos.md) | the decision model and optional embeddings | `/v1/chat/completions`, `/v1/embeddings`, `X-Argos-Priority: high` |
| MCP servers ([A.U.T.O](auto.md), [Radio Tower](radio-tower.md), [Workshop](workshop.md), Home Assistant …) | the tools it hands over | their `/mcp` with their own keys, named in `servers.json` (`token_env`) |

## Rules that matter

- It adds no powers. Upstream keys decide what a tool can do, and an A.U.T.O
  proposal still waits for Wizard's Yes.
- The caller's allow list applies before the model sees the tools, after it
  picks, and on every call. Only handed tools run.
- The model picks only names from the list it was shown. A bad answer falls
  back to word search.
- Memory keeps tool counts and ask words, never tool arguments or results.
- Model calls go through Argos, behind `GMT_MODEL_CALLS=off`.

## Where to read more

- [README](https://github.com/Wizard815/getmytools/blob/main/README.md): settings, test numbers
- [docs/design.md](https://github.com/Wizard815/getmytools/blob/main/docs/design.md): how a pick is made, memory, related work
- [docs/harnesses.md](https://github.com/Wizard815/getmytools/blob/main/docs/harnesses.md): Hermes Studio, Studio-cli, Claude Code, plain HTTP
