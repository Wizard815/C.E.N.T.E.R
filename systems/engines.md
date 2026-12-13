# Model engines

What actually runs the models behind [Argos](argos.md). All forks, kept close
to upstream, tuned for AMD MI50 (gfx906) cards.

| Repo | What | Notes |
|---|---|---|
| [mx-llama.cpp-Rocm10](https://github.com/Wizard815/mx-llama.cpp-Rocm10) | llama.cpp fork for multi-GPU inference: multi-stage tensor parallelism, MTP and other speculative decoding, gfx906 kernel tuning | branch `master`; server default port 8000 |
| [whisper.cpp-rocm10-gfx906](https://github.com/Wizard815/whisper.cpp-rocm10-gfx906) | whisper.cpp fork for gfx906 on a custom ROCm 10 build; adds lazy load, `/unload` and idle unload to `whisper-server` | work in progress |
| [odysseus](https://github.com/Wizard815/odysseus) | self-hosted AI workspace (chat, agents, research, docs); its Cookbook's launch commands become Argos profiles | branch `dev`; AGPL |

Also behind Argos: Kokoro (text to speech), sidecar engines Argos starts
on demand (quartz, llaminar, maya), and ComfyUI for pictures and 3D models.

## ComfyUI (pictures and 3D)

ComfyUI runs in its own container (`comfyui`, image
`mixa3607/comfyui-gfx906`, port 8188 on `ai_net`) from Argos's
[docker/comfyui](https://github.com/Wizard815/argos/tree/main/docker/comfyui).
Argos does not start it. Argos starts `argos-comfy`, a bridge in the Argos
image, as the model `comfyui`; its aliases are the saved workflows:

| Model | Makes |
|---|---|
| `img-sdxl` | a picture (any SDXL checkpoint) |
| `img-pixel` | pixel art (SDXL + pixel-art-xl LoRA, snapped to a grid) |
| `img-pixel-photo` | pixel art of a photo |
| `mesh-image` | picture -> textured GLB (TripoSG + Hunyuan3D-2.1 Paint) |
| `mesh-dnd`, `mesh-dnd-gray` | text -> DnD-style character -> GLB (textured or plain) |

Apps call `/v1/images/generations`, `/v1/images/edits` or the new
`/v1/meshes/generations` on Argos with an Argos key. Callers send values
only, never a workflow. When Argos unloads the model, the bridge tells
ComfyUI to free the card. The 3D nodes are untested on gfx906 so far.
Guide: [comfyui-images-and-3d](https://github.com/Wizard815/argos/blob/main/docs/kb/guides/model-runtime/comfyui-images-and-3d.md).

## argos-train (LoRAs)

Trains LoRAs for Argos's Train tab: Hugging Face PEFT on mixa3607's gfx906
PyTorch (ROCm 10.1), fp16 (no bf16 on the MI50), converter from the
mx-llama.cpp fork. Unsloth and Axolotl don't support gfx906. The LoRA lands
in `models/loras/house/`. Guide:
[train-loras](https://github.com/Wizard815/argos/blob/main/docs/kb/guides/model-runtime/train-loras.md).
Untested on a real MI50 so far.

Hardware: MI50s on Unraid (32 GB each), one more MI50 on the second PC via
`argos-node`, and an NVIDIA P4 used by the `gpu` runner.

_As of 2026-12-13._
