# Argos Builder

The profile builder from [Argos](argos.md), on its own. It sees your models,
lets you build a `llama-server` launch profile for each, and writes it out for
copy and paste into llama-swap, Argos, LiteLLM, Open WebUI and others. For
Wizard, so configs get built in a page instead of nano or vim.

- **Repo:** [Wizard815/argos-builder](https://github.com/Wizard815/argos-builder) (Go)
- **Runs on:** Unraid (planned), port 8082, one container
- **Status:** built and tested with fake models; not deployed, as of 2026-12-06

## What it does

- Reads GGUF headers in a models folder (read-only): arch, size, quant,
  trained context, experts, vision projectors. Can also list the models of
  any OpenAI-compatible server (`AB_SOURCES`, e.g. Argos).
- Builds profiles flag by flag, with a rough VRAM/RAM estimate and warnings.
- Exports: llama-swap/Argos `config.yaml`, llama-server presets
  (`models.ini`), LiteLLM `model_list`, Open WebUI model import JSON, Ollama
  Modelfile, docker compose, a plain command, a backup.
- Imports a command, a llama-swap/Argos config, a `models.ini` or a backup.

## Talks to

| Who | Why | How |
|---|---|---|
| models folder | read GGUF headers | read-only mount at `/models` |
| [Argos](argos.md) (optional) | list the models it serves | `GET /v1/models`, `AB_SOURCE_ARGOS_KEY` if Argos needs a key |

Nothing calls it, and it starts no models. Its output is text you paste.

## Rules that matter

- Never writes to the models folder; never runs a command.
- Paths are rewritten to where the server sees the models (Settings), so a
  wrong setting gives configs with wrong paths. Check one by hand first.
- `AB_TOKEN` is optional; leave it empty only on a trusted LAN.
- Flags differ between llama.cpp builds; `llama-server --help` wins.

## Where to read more

[README](https://github.com/Wizard815/argos-builder/blob/main/README.md),
[AGENTS.md](https://github.com/Wizard815/argos-builder/blob/main/AGENTS.md)
