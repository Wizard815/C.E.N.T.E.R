# Model engines

What actually runs the models behind [Argos](argos.md). All forks, kept close
to upstream, tuned for AMD MI50 (gfx906) cards.

| Repo | What | Notes |
|---|---|---|
| [mx-llama.cpp-Rocm10](https://github.com/Wizard815/mx-llama.cpp-Rocm10) | llama.cpp fork for multi-GPU inference: multi-stage tensor parallelism, MTP and other speculative decoding, gfx906 kernel tuning | branch `master`; server default port 8000 |
| [whisper.cpp-rocm10-gfx906](https://github.com/Wizard815/whisper.cpp-rocm10-gfx906) | whisper.cpp fork for gfx906 on a custom ROCm 10 build; adds lazy load, `/unload` and idle unload to `whisper-server` | work in progress |
| [odysseus](https://github.com/Wizard815/odysseus) | self-hosted AI workspace (chat, agents, research, docs); its Cookbook's launch commands become Argos profiles | branch `dev`; AGPL |

Also behind Argos: Kokoro (text to speech) and sidecar engines Argos starts
on demand (quartz, llaminar, maya).

Hardware: MI50s on Unraid (32 GB each), one more MI50 on the second PC via
`argos-node`, and an NVIDIA P4 used by the `gpu` runner.

_As of 2026-12-03._
