# drawtoasset (Argos Images: From a drawing)

Turns Wizard's own drawings into rigged, coloured 3D models with headless
Blender, shows dozens of versions at once, and learns Wizard's taste from
star ratings to pick the next batch. Since 2026-12-13 it is part of Argos:
the **From a drawing** panel on the Images page. For game assets (Steam), so
it stays on the "no generative AI in shipped content" side.

- **Repo:** inside [Wizard815/Argos](https://github.com/Wizard815/Argos) (`internal/draw/`). The old Wizard815/drawtoasset repo is retired.
- **Runs on:** the Argos engine (`/api/draw/*`, Argos login and keys). Blender 4.5.17 is an Engines → Others add-on in `/data/runners/blender`, or a separate `argos-blender` container (`docker/blender`, `ARGOS_BLENDER_TOKEN`). CPU only.
- **Status:** built and tested in the cloud (Go tests, a real Blender batch); not on the real Argos yet, as of 2026-12-13

## What it does

- Blender makes every model with fixed algorithms: fill the outline, inflate
  each drawn part, project the drawing on as colours (palette for blank line
  art), low poly option, rig from the outline's centre lines with bone-heat
  weights. About 1 s per model on the CPU.
- Rate models 1 to 5, lock settings, "more like this", set settings by hand,
  pick any batch, select and delete (stars kept).
- A Gaussian process learns from the stars only and picks the next batch's
  settings. Ratings carry over to new drawings.
- A tweak in words ("bigger head") becomes setting numbers through the Argos
  model `assistant` (the Assistant's chat model).
- **Keep** copies a model into the Images gallery with `made_by: blender`.
  Only this path sets it. ComfyUI results are always `ai`.

## Talks to

| Who | Why | How |
|---|---|---|
| Argos Images | gallery, Steam-safe badge | Keep (`POST /api/draw/projects/{id}/variants/{vid}/keep`) |
| Argos Images 3D figure (ComfyUI) | optional step 2 | picture into Your pictures; the result is AI 3D and needs Steam disclosure. One way: nothing comes back into From a drawing |
| Argos `/v1` | words to settings | model `assistant`, `X-Argos-Priority: low` |

## Rules that matter

- Blender makes everything that ships. Never add image-to-3D, AI texturing
  or AI rigging to this panel. Learning parts only pick numbers.
- The handoff to 3D figure is one way. Results are labelled "No AI · Blender"
  or "AI · disclose on Steam".

## Where to read more

- Argos `internal/draw/` and the Images guide in Argos `docs/kb/`.
