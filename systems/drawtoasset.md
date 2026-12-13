# drawtoasset

Turns Wizard's own drawings into rigged, coloured 3D models with headless
Blender, shows dozens of versions at once, and learns Wizard's taste from
star ratings to pick the next batch. An Argos add-on, next to the ComfyUI
Images page. For game assets (Steam), so it stays on the "no generative AI
in shipped content" side.

- **Repo:** [Wizard815/drawtoasset](https://github.com/Wizard815/drawtoasset) (Go + a Blender Python script)
- **Runs on:** Unraid or any Docker host (planned), port 8160, one container, CPU only
- **Status:** built and tested (Go tests, real Blender in Docker); not deployed, as of 2026-12-13

## What it does

- Blender makes every model with fixed algorithms: fill the outline, inflate
  it, project the drawing on as colours (palette for blank line art), low
  poly option, rig from the outline's centre lines with bone-heat weights.
  About 1 s per model on the CPU.
- A page to rate models 1 to 5 from the keyboard, lock settings, ask for
  "more like this", and download GLB or .blend.
- A Gaussian process learns from the stars only and picks the next batch's
  settings. Ratings carry over to new drawings.
- With Argos set (`DTA_ARGOS_URL`), a tweak in words ("bigger head") becomes
  setting numbers through the Argos Assistant's chat model. It follows
  whatever model is picked under Settings -> Assistant. No embeddings.

## Talks to

| Who | Why | How |
|---|---|---|
| [Argos](argos.md) (optional) | words to settings | `POST /v1/chat/completions`, model `assistant` (Argos swaps in the Assistant's chat model; older Argos: read `GET /api/assistant/status`), `X-Argos-Priority: low`, `DTA_ARGOS_KEY` with scheduler access read |
| [Argos](argos.md) (optional) | step 2: 3D from a picture | `POST /api/images/upload` (`from: drawtoasset`), then the browser opens `#images?pic=<id>&kind=mesh-image`. One way: Argos never calls back. The result is AI 3D (Steam disclosure) |
| Argos sidebar | link + health dot | Argos Settings → Add-ons polls `GET /api/me` (401 counts as up) |

Nothing else calls it, and nothing comes back from Argos. It is not the ComfyUI stack: image-to-3D models there
make AI content that needs Steam disclosure; drawtoasset doesn't use them.

## Rules that matter

- Never add a generative model (image-to-3D, AI texturing, AI rigging); the
  learning parts only pick numbers.
- Blender's GPU paths don't support the MI50 (gfx906), so it renders on the
  CPU. Cap its CPUs so big batches don't slow the models.
- `DTA_TOKEN` is the login; without it anyone on the LAN can use it.
- Rigs are a flat skeleton in the drawing's plane: a start, not a final rig.

## Where to read more

[README](https://github.com/Wizard815/drawtoasset/blob/main/README.md),
[Steam notes](https://github.com/Wizard815/drawtoasset/blob/main/docs/steam.md),
[how it works](https://github.com/Wizard815/drawtoasset/blob/main/docs/how-it-works.md)
