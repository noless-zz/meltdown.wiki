# Skins

A skin pack changes how surfaces in Meltdown look: the mine walls, the cockpit, the ship's hull, and the home base walls and floor. Skins are a **developer feature** for now (decision record [0014](https://github.com/noless-zz/meltdown/blob/main/docs/decisions/0014-skins-as-a-dev-feature.md)); pilots get access later.

This page says what exists today, how a pack is laid out, and how to prepare images with a local image model so they are ready when the loading tools land.

*Last checked against `main` on 3 December 2026.*

## What works today

| Part | What it does | State |
| --- | --- | --- |
| 1. Pack format and loader ([#1561](https://github.com/noless-zz/meltdown/issues/1561)) | A pack is read, checked and applied; the `default` pack is the look the game ships with | In the build |
| 2. Cockpit, hull and home base slots ([#1648](https://github.com/noless-zz/meltdown/issues/1648)) | Those surfaces take their look from the pack as well | In the build |
| 3. Packs from the headset's storage, `tools/push_skin.ps1` ([#1725](https://github.com/noless-zz/meltdown/issues/1725)) | Load a pack onto the headset without a new build | **Not built yet** |
| 3b. Pack list in the dev menu ([#1726](https://github.com/noless-zz/meltdown/issues/1726)) | Switch packs live in the headset | **Not built yet** |
| 4. `docs/skins.md`, a prompt file per slot, `tools/make_skin.ps1` ([#1727](https://github.com/noless-zz/meltdown/issues/1727)) | Turn a folder of images into a valid pack | **Not built yet** |
| 5. Skin preview scene in the desktop build | See a pack on the real assets before sending it to the headset | Not filed yet |
| 6. Skin workbench (runs a local image model) | Generate, preview, pack and send from one Windows tool | Not filed yet |

**So today a custom pack cannot be loaded on the headset or switched in the game.** What can be done now is to make the images and lay out the folder, following the rules below, which come from the loader that is already in the build.

## What a pack is

A folder whose name is the pack's id, holding a manifest `skin.json` and PNG files:

```
my-first-skin/
  skin.json
  wall_albedo.png
  wall_normal.png
  cockpit_albedo.png
  ...
```

### The slots

Five surfaces, each with four textures. A slot is named `&lt;surface&gt;.&lt;texture&gt;`.

| Surface | What it covers | One tile covers |
| --- | --- | --- |
| `mine_wall_rock` | Mine tunnel and room walls | 2.0 m |
| `cockpit` | Cockpit frame and console surfaces | 0.5 m |
| `ship_hull` | Your own ship, seen on its cradle at the home base | 1.0 m |
| `base_walls` | Home base walls | 2.0 m |
| `base_floor` | Home base floor | 2.0 m |

| Texture | What it is |
| --- | --- |
| `albedo` | The colour of the surface, with no shadows or highlights painted in |
| `normal` | Fine bumps and grooves (the usual blue-purple normal map) |
| `roughness` | Grey image: dark is shiny, light is matt |
| `emission` | What glows by itself; black where nothing glows |

A slot left as `""` keeps the default look for that texture. **A pack can fill only some slots**, so a first pack can be one albedo image for the mine wall and nothing else.

### Rules the loader enforces

A pack that breaks any of these is refused with the reason, and the default look stays.

- Files are **PNG**, sitting directly in the pack folder (no sub-folders).
- Every image is **square**, with a **power-of-two** side from **4 to 2048** pixels (256, 512, 1024, 2048 are the useful ones).
- The pack's `id` in `skin.json` is the folder's name; `name` is a non-empty display name.
- Every filled slot names its `file`, `source`, `generator` and `licence`.
- No unknown keys in `skin.json`.
- All textures together stay within **64 MiB of texture memory**, counted as below.

### The memory budget

Each texture counts as `side x side x 16 / 3` bytes (uncompressed, with its smaller copies for distance).

| Side | Memory per texture | How many fit in 64 MiB |
| --- | --- | --- |
| 256 | 0.3 MiB | all 20 slots, easily |
| 512 | 1.3 MiB | all 20 slots (27 MiB) |
| 1024 | 5.3 MiB | 12 |
| 2048 | 21.3 MiB | 3 |

A sensible first split: **1024 for the five albedo images, 512 for everything else** (about 47 MiB). All twenty slots at 1024 is over the budget and will be refused.

### A minimal `skin.json`

```json
{
	"id": "my-first-skin",
	"name": "My first skin",
	"slots": {
		"mine_wall_rock.albedo": {
			"file": "wall_albedo.png",
			"source": "made on my PC, prompt in the notes below",
			"generator": "local SDXL, ComfyUI",
			"licence": "CC0-1.0"
		},
		"mine_wall_rock.normal": "",
		"mine_wall_rock.roughness": "",
		"mine_wall_rock.emission": ""
	}
}
```

The complete example the tests use is [`game/tests/fixtures/skins/swap`](https://github.com/noless-zz/meltdown/tree/main/game/tests/fixtures/skins/swap), and the shipped pack is [`game/data/skins/default`](https://github.com/noless-zz/meltdown/tree/main/game/data/skins/default). A pack may also carry a `values` block that tunes the wall shader's numbers; see the default pack for the names.

## Making the images with a local image model

Images are made on your own PC, or made elsewhere and brought in as files. The game and the build never call an image service, and no key goes in the repository.

### What makes a texture work in the headset

- **It must tile.** The image repeats edge to edge, so the left edge has to match the right and the top the bottom. Turn on your tool's seamless or tiling option (in ComfyUI, a tiling or circular-padding node or a seamless-texture workflow; in other front ends, the "tiling" switch). Check by placing the image 2 x 2 in any image viewer: no visible seam.
- **Flat, even light.** No shadows, no highlights, no perspective. The game lights the surface itself; baked light looks wrong as you fly past.
- **Calm at speed.** Many small, high-contrast marks rushing through the edge of view are uncomfortable in VR. Prefer large, sparse features, low contrast, and structure that could run along a tunnel (seams, ribs, strata) over busy noise.
- **Dark and readable.** The mine is dark on purpose. Keep albedo in the dark to middle range so robots, pickups, hazards and guide lights still stand out. A pack may not hide them.
- **Sized to the tile.** A wall tile covers 2 m; a cockpit tile covers 0.5 m. A bolt that looks right on the cockpit texture is four times too small on a wall texture.
- **Original work only.** Nothing from the original Descent games or any other game: no names, logos, level textures or look-alike copies.

### Example prompts

Written for an SDXL-class or Flux-class model at 1024 x 1024 with tiling on. Treat them as starting points and change the nouns to taste. The negative prompt applies to models that take one.

**Shared negative prompt**

```
perspective, depth, horizon, scene, room, objects, shadows, cast shadow, highlights, specular glare, vignette, text, letters, logo, watermark, frame, border, people, blurry, low resolution
```

**`mine_wall_rock.albedo`: rock with ore**

```
seamless tileable texture, top-down flat orthographic view, dark basalt mine wall, broad horizontal rock strata, a few thin dull copper ore veins, large smooth areas, low contrast, even diffuse lighting, no shadows, matte, physically based albedo map, 4k detail
```

**`mine_wall_rock.albedo`: built tunnel**

```
seamless tileable texture, flat orthographic view, dark gunmetal industrial wall panels, large rectangular plates with thin recessed seams, sparse rivets along the seams, light wear at panel edges, muted blue-grey, low contrast, even diffuse lighting, no shadows, albedo map
```

**`cockpit.albedo`**

```
seamless tileable texture, flat orthographic view, fine brushed dark anthracite metal with a subtle woven carbon pattern, very small uniform grain, no scratches, no markings, low contrast, even diffuse lighting, albedo map
```

**`ship_hull.albedo`**

```
seamless tileable texture, flat orthographic view, painted spacecraft hull plating, off-white ceramic panels with narrow dark panel lines, faint soot streaks, a few small chipped-paint spots showing grey primer, even diffuse lighting, no shadows, albedo map
```

**`base_walls.albedo`**

```
seamless tileable texture, flat orthographic view, clean hangar wall cladding, wide vertical ribbed steel sheets, warm grey paint, subtle scuffs near the bottom, low contrast, even diffuse lighting, no shadows, albedo map
```

**`base_floor.albedo`**

```
seamless tileable texture, top-down orthographic view, sealed concrete hangar floor, large square slabs with thin expansion joints, faint tyre marks and oil stains, mid grey, low contrast, even diffuse lighting, no shadows, albedo map
```

**`*.emission`: glowing detail (optional)**

```
seamless tileable texture, flat orthographic view, pure black background, a few thin straight glowing cyan lines and small dots, sparse, no glow halo, high contrast emission mask
```

Keep emission sparse and dim on mine walls: it adds light to a place that is meant to be dark.

### Normal and roughness maps

Image models are good at albedo and poor at correct normal maps. The usual route is to **derive** them from the albedo image with a texture tool (for example Materialize, or a normal-map and roughness node in your image workflow), then check the result tiles too. Leaving `normal` and `roughness` as `""` is fine for a first pack: the default surface detail stays.

### Settings that usually help

- 1024 x 1024 output, then downscale to 512 where the budget needs it. Do not upscale small images.
- Tiling on for both axes.
- Several seeds per prompt; pick the calmest one, not the most striking.
- Save as PNG. Keep a text file beside the images with the prompt, model and seed for each: the manifest's `source` and `generator` fields need it, and so does [`docs/licences.md`](https://github.com/noless-zz/meltdown/blob/main/docs/licences.md) if a pack is ever added to the repository.

## Trying a pack

Not possible on the headset yet. When parts 3, 3b and 4 are merged the steps will be: run the pack script on a folder of images, push the pack to the headset with `tools/push_skin.ps1`, and pick it from the dev menu's pack list. This page will be updated with the exact commands then; until that happens, do not rely on command names given here.

## Where Git LFS comes in

Git LFS is the repository's rule for **any** large media file that is committed (images, sound, models, fonts): files over 1 MB go through LFS ([#1621](https://github.com/noless-zz/meltdown/issues/1621)). It is not specific to skins. A pack you make and push to your own headset is never committed, so LFS does not touch it. LFS only matters for a pack that is added to the repository to ship inside the build.
