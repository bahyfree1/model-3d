# model-3d — one photo in, one 3D model out

A single static page. Pick a photo of a character, press one button, get a `.glb` you can open in
Blender. No account, no card, no server of our own.

Live: https://bahyfree1.github.io/model-3d/

---

## What runs where

| Piece | Where it runs |
| --- | --- |
| The page (UI, upload, download) | GitHub Pages, static `index.html` in this repo |
| Image-to-3D inference | Hugging Face Space `tencent/Hunyuan3D-2`, called straight from the browser |
| The API client | `@gradio/client@2.9.0` loaded from `https://esm.sh` at click time |
| Nothing else | there is no backend, no key on a server, no Cloudflare Worker |

The page calls the Space's public Gradio endpoint directly. Hugging Face serves the Space API with
CORS open, so the browser can post to it from `bahyfree1.github.io`.

## The endpoint and its parameters

Endpoint: `POST /call/shape_generation` (through `@gradio/client` → `app.predict('/shape_generation', [...])`).

The argument array is positional. Order matters; it must match the Space's signature:

```js
[
  'a cute cartoon character toy, single object, clean background', // caption (prompt text)
  photoFile,      // the uploaded image
  null, null, null, null,   // mv_image_front / back / left / right (optional multi-view)
  30,             // steps
  5.5,            // guidance scale
  0,              // seed
  256,            // octree resolution
  true,           // remove background
  8000,           // num chunks
  true            // randomize seed
]
```

Returns an array; `data[0]` is the mesh file (`white_mesh.glb`), `data[2]` is a stats object with
`number_of_faces`, `number_of_vertices` and per-stage timings.

The returned GLB has **POSITION only**: no normals, no material, no colour. Anything that displays
it has to compute normals and assign a material first.

## The free GPU allowance, and the token

The Space runs on Hugging Face **ZeroGPU**. Anonymous use is free but the allowance is per network
address and it is small: a handful of generations, then the Space answers

> You have exceeded your ZeroGPU runs limit. Authenticate with a Hugging Face token for more quota

and the page shows a token field instead of a model. A free-account token lifts that; no card, no
paid plan. The token is stored in the browser's `localStorage` under `hf_token` and is passed to the
client as `Client.connect(space, { hf_token })`.

The account to use is the one that already exists for this project's other tools
(`bahyfree1` on Hugging Face). Nothing needs to be registered.

Free accounts also cap a single GPU request at **120 s**. That matters for engine choice, see below.

## Measured result (his capybara, on the live page)

Input: a 768 px front still of the capybara character, clean white background.

| Measure | Value |
| --- | --- |
| Ready on the live page | about 25 s end to end (queue + upload + generation) |
| Engine time reported by the Space | ~6–7 s (5.8 s shape generation + ~1 s background removal + export) |
| Output file | 11.2 MB GLB (11.8 MB on an earlier run at the same settings) |
| Triangles | 775,952 (410,036 after glTF export in one run; the count varies with octree settings) |
| Topology | single mesh, watertight, 0 non-manifold edges |
| Colour | none — shape only |

Checked by downloading the file the page produced and opening it in Blender.

## Limits actually hit while building this

- **Texture is not available free.** `tencent/Hunyuan3D-2`'s textured endpoint (`/generation_all`)
  is broken on the Space right now and returns a server error (`texgen_worker is not defined`).
  `tencent/Hunyuan3D-2.1` requests a 270 s GPU window and `microsoft/TRELLIS.2` requests 360 s;
  free ZeroGPU refuses anything over 120 s before it runs. So shape only, until a token is supplied
  or a different host is used.
- **Quota is per network.** It ran first try on a fresh network and failed on a network that had
  already used its allowance that day.
- **First load can fail if `esm.sh` is cold.** The client is imported lazily inside the click handler
  and retried; the page tells the user to press the button again rather than dying silently.
- **The in-page 3D viewer was removed.** `model-viewer` loaded the mesh but drew nothing, because the
  GLB has no normals and no material. A client-side normal fix did not render either. The page now
  shows a "model ready" card with size, triangle count and a download button instead of an empty box.
- **No in-browser texture, no rigging.** Rigging is done afterwards in Blender (automatic weights
  work on the watertight mesh).

## How to change or rebuild it

The whole page is `index.html`. Edit it, commit to `main`, and GitHub Pages republishes in about a
minute. There is no build step and no dependencies to install.

Common changes:

- **Different engine.** Change the Space id in `Client.connect('...')` and the endpoint name in
  `app.predict('...')`, then reorder the argument array to match that Space's signature. Check the
  signature with `view_api` before changing anything.
- **Higher or lower detail.** `octree_resolution` (192 / 256 / 384) trades detail for time;
  `steps` 20–30 is the useful range.
- **Better input handling.** `remove background` is on; turning it off helps photos that already have
  a clean, plain background.
- **Adding colour later.** Use a Space that returns a textured GLB (Hunyuan3D-2.1 `/generation_all`
  or TRELLIS.2) with a token, or bake vertex colour from the photo. Expect the file to grow to
  tens of MB.
- **Putting a viewer back.** Load the GLB with `three.js`, run `geometry.computeVertexNormals()`,
  assign a material, then render in your own canvas. Do not hand the raw Space output to a viewer
  that expects normals.

## Related, not in this repo

The other half of the 3D work — building models from code with exact dimensions — is done in Blender
with its Python API, headless, no GPU needed. That pipeline produced a rigged capybara (armature plus
a 48-frame action exported inside the GLB) and a print-ready STL. It lives with the agent's working
files, not here; ask for it if it needs to become a tool too.

## Card

- `index.html` — the page
- `README.md` — this file
