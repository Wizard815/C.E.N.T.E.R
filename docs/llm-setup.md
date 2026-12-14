# The homelab LLM setup

_As of 2026-12-14._ This page covers which models run where, which app gets
which model, and the traps that already bit. [Argos](../systems/argos.md)
explains the hub itself, and [Model engines](../systems/engines.md) covers
what runs under it. The live truth is Argos's `config.d/` on the Unraid box,
mainly `selectors.apps.yaml`, `models.local.yaml`, `models.codebox.yaml` and
`models.cuda.yaml`.

## The one rule

Every model call goes through Argos. Apps ask for an **Argos name** (a
selector or alias like `titan-agent`), never a real model file. To swap a
model, change the selector's target in Argos. You don't touch the app.

```mermaid
flowchart LR
  subgraph Apps
    faith[F.A.I.T.H]
    titan[T.I.T.A.N]
    auto[A.U.T.O]
    alx[Alexandria]
    ha[Home Assistant]
    omi[Omi]
    radio[Radio Tower]
    ovs[Overseer]
  end
  argos[(Argos /v1<br/>LAN port 8081)]
  subgraph Unraid
    mi50a[MI50 #0 32 GB]
    mi50b[MI50 #1 32 GB]
    p4[Tesla P4 8 GB]
    cpu[CPU sidecars]
  end
  subgraph PC2[Second PC]
    mi50c[MI50 16 GB]
    t400[T400 4 GB]
  end
  faith & titan & auto & alx & ha & omi & radio & ovs --> argos
  argos --> mi50a & mi50b & p4 & cpu
  argos -- argos-node --> mi50c & t400
```

## The cards

| Card | Where | What it's for |
|---|---|---|
| 2x MI50 (32 GB each) | Unraid | the big shared models: FAITH's 35B, Alexandria's DnD DM and players, sidecars (quartz, llaminar, maya), ComfyUI on card 0 |
| Tesla P4 (8 GB) | Unraid | small always-ready models (`cuda-*`): the 2B guard and decision model |
| MI50 (16 GB, Pro VII vBIOS) | second PC | bigger test models, Alexandria chat, Ornith 9B and Gemma 4 12B copies |
| T400 (4 GB) | second PC | tiny fast models: the Home Assistant model, reranker |
| CPU | both | voice (Cohere STT, Kokoro), speaker embeddings, some embeddings |

The Unraid MI50s run hot until the case fans are upgraded. **Heavy GPU tests
go to the second PC**, not Unraid. A thermal guard stops models past 95 °C.

## Who uses what

| App | Argos name | Model today | Why this one |
|---|---|---|---|
| F.A.I.T.H | `faith` | `faith-qwen3.6-35b-a3b` (split over both Unraid MI50s) | best tool use for the house; shared with T.I.T.A.N and A.U.T.O |
| T.I.T.A.N guard | `titan-guard` | Qwen3.5 2B no-think on the P4, then Gemma 4 E4B | reads every message first; must be instant |
| T.I.T.A.N helper | `titan-agent` | FAITH's 35B, then Ornith 1.5 9B | usually already loaded, costs no extra VRAM |
| T.I.T.A.N fallback | `titan-fallback` | Ornith 9B, then the 2B | different model on purpose |
| A.U.T.O decide | `auto-decide` | Qwen3.5 2B on the P4 | one JSON answer per problem |
| A.U.T.O chat | `auto-chat` | FAITH's 35B, then Ornith 9B | only escalated problems |
| A.U.T.O fallback | `auto-fallback` | Ornith 9B, then Gemma 4 E4B | |
| Home Assistant | `codebox-gemma-4-e2b-it-q4_k_xl` | Gemma 4 E2B QAT on the T400 | 10 of 10 house commands, about 1 s, 1.4 GB. See [Home Assistant](../systems/home-assistant.md) |
| Alexandria | own profiles (`qwen4-gsq-dnd-*`, Gemma 4 26B DM) | DM + players on both Unraid MI50s; chat on the second PC | Alexandria holds them itself, not Argos pins |
| Radio Tower | `radio` | 2B, but **model calls are off** | the 2B made up "I fixed..." stand-ups |
| Speech to text (FAITH, HA, Omi) | `whisper-1` | Cohere Transcribe 2B | `whisper-1` points at Cohere since 2026-12-13 |
| Text to speech | `tts-1`, `kokoro` | Kokoro | default voice `af_heart` |
| Rerank | `reranker` | Qwen3 Reranker 0.6B | |
| Embeddings | per app | Overseer: nomic / CPU profile; Omi: `omi-nomic-embed-v2-moe` | changing the embed model means a reindex |

`warm` selectors pick the first target that's already loaded. If none is,
they load the first one.

## Adding a model or an app

1. Put the GGUF in LLMBin on the light pool, or in `/data/llmbin` on the
   second PC.
2. Add an entry to the right `config.d/models.*.yaml` file. Copy a
   neighbour's flags and keep a `.bak-YYYYMMDD-<why>` of the old file.
3. Reload Argos. If the reload is refused, look for a leftover name in
   `scheduler.generated.yaml` that points at a removed model.
4. Point a selector at it. Don't hand the app a real model name.
5. Give the app its own Argos key, and have it send `X-Argos-App` (plus
   `X-Argos-Priority: low` for background work).
6. Test with a small script outside Argos first if you're comparing models.
   [L.A.B](../systems/labs.md) runs saved model tests.

## Traps that already bit

- **Split mode.** A model with `--split-mode none` piles everything on one
  card (FAITH's 35B took 26 GB of card 0). The scheduler counted both cards
  and never unloaded the other model, so FAITH crashed. Big models use
  `--split-mode layer`.
- **Thinking eats the answer.** Thinking models spend `max_tokens` thinking
  and return nothing. Apps that want short answers send
  `enable_thinking: false` and leave room in `max_tokens`. Radio Tower doesn't
  yet, which is one reason its model calls are off.
- **`-c` is the total context**, split over parallel slots. `-c 32768 -np 4`
  gives each slot 8K.
- **Tiny models invent work.** 2B models happily report fixes they never
  made. Keep them to yes/no, routing and JSON. Never let them write reports.
- **Qwen3.5's hybrid attention is slow to read prompts on the T400**
  (32 to 65 tok/s). That's why Gemma 4 E2B serves Home Assistant.
- **turbo3 KV cache** makes prefill about 10x slower. It's only for very long
  contexts.
- **TTL.** `ttl` unloads a model after that many seconds unused. HA's Gemma
  has `ttl 3600`, so the first question after an hour waits about 5 s.
- **Base models are hidden.** Callers from outside get a 404 for scanned
  models with no profile. Add a profile, or list the model in
  `model_toggles.json`.

## Where to read more

- [Argos configuration](https://github.com/Wizard815/argos/blob/main/docs/configuration.md)
- [Argos GPU nodes](https://github.com/Wizard815/argos/blob/main/docs/kb/guides/routing/gpu-nodes.md)
- [Join the hive](hive.md): adding the second PC
- [Who talks to whom](connections.md#model-traffic-everything--argos)
