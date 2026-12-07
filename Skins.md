# Skins

A skin pack changes how surfaces in Meltdown look: the mine walls, the cockpit, the ship's hull, and the home base walls and floor. Skins are a **developer feature** for now (decision record [0014](https://github.com/noless-zz/meltdown/blob/main/docs/decisions/0014-skins-as-a-dev-feature.md)); pilots get access later.

Use this guide to make, check, preview and load a texture pack with the developer tools now in `main`. Skins change presentation only, not simulation or balance.

*Last checked against `main` at `36e2e7f` on 7 December 2026.*

## What works today

| Part | What it does | Current state |
| --- | --- | --- |
| 1. Pack format and loader ([#1561](https://github.com/noless-zz/meltdown/issues/1561)) | Reads, checks and applies a pack; `default` preserves the shipped look | Merged |
| 2. Surface slots ([#1648](https://github.com/noless-zz/meltdown/issues/1648)) | Adds cockpit, ship hull and home base surfaces | Merged |
| 3. Headset storage and push script ([#1725](https://github.com/noless-zz/meltdown/issues/1725), [PR #1803](https://github.com/noless-zz/meltdown/pull/1803)) | Pushes a pack to the developer build without rebuilding | Merged |
| 3b. Developer menu pack list ([#1726](https://github.com/noless-zz/meltdown/issues/1726), [PR #1812](https://github.com/noless-zz/meltdown/pull/1812)) | Selects a pack live and remembers the developer's choice | Merged |
| 4. Prompts and pack script ([#1727](https://github.com/noless-zz/meltdown/issues/1727), [PR #1809](https://github.com/noless-zz/meltdown/pull/1809)) | Provides a prompt for every supported surface and validates image folders | Merged |
| 5. PC preview ([#1815](https://github.com/noless-zz/meltdown/issues/1815), [PR #1835](https://github.com/noless-zz/meltdown/pull/1835)) | Shows the pack on game assets under game lighting | Merged |
| 5b. Preview comparison and checks ([#1816](https://github.com/noless-zz/meltdown/issues/1816), [PR #1840](https://github.com/noless-zz/meltdown/pull/1840)) | Toggles against `default`; reports loader, memory and surface checks | Merged |
| 6. Windows skin workbench ([#1866](https://github.com/noless-zz/meltdown/issues/1866), [PR #1931](https://github.com/noless-zz/meltdown/pull/1931)) | Generates albedo images with local ComfyUI and builds a pack | Merged; preview and transfer use separate commands |
| 7. Ship hull mapping ([#1905](https://github.com/noless-zz/meltdown/issues/1905), [PR #1926](https://github.com/noless-zz/meltdown/pull/1926)) | Maps hull textures in ship space, with a documented orientation | Merged; headset appearance still needs the owner's check |

The skin loader, local-model workbench, pack generator, PC preview, headset transfer and developer-menu selection are in current `main`. These are developer features, not a way for pilots to make or share skins. Robots, icons, pickups and hazards are not current skin targets; hazards, pickups and robots stay drawn by the game.

## Prepare a pack: the short version

![Illustrated deployment workflow from an image through packing, preview, headset transfer and developer-menu selection](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skin-deployment-workflow.svg)

*Deployment overview: this is an illustration of the steps, not a screenshot of the tools. The full commands and prerequisites are below.*

1. Use the Windows workbench below to generate albedo images from the five project prompts and build a pack, or make images separately and use the manual pack script.
2. For manually supplied maps, save each as a square PNG named `<target>.<texture>.png` at least as large as the size listed below. Keep the prompt, model, seed, source and licence details.
3. If making a pack manually, run `tools\make_skin.ps1` to resize and check the images and write `skin.json`. Inspect its output and fix any reported seams or invalid files.
4. Open the pack in the PC preview. Check every view, lighting mode and the pass/fail panel; compare it with `default`.
5. With a debuggable build on a Quest connected through adb, run `tools\push_skin.ps1`, then select the pack in the developer menu's **Skin** entry.

![Desktop development build showing the mine](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/mine-desktop.png)

*Existing desktop build: reference for mine-wall readability, not a custom-pack preview.*

![Desktop development build showing the home base](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/home-base-desktop.png)

*Existing desktop build: reference for the base walls, floor and ship, not a custom-pack preview.*

## What a pack is

A folder whose name is the pack's id, holding a manifest `skin.json` and PNG files:

```
my-first-skin/
  skin.json
  mine_wall_rock.albedo.png
  cockpit.albedo.png
  ...
```

![The existing test pack folder on GitHub, showing the manifest and texture files](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skins-fixture-folder.png)

*Screenshot of the real [test fixture](https://github.com/noless-zz/meltdown/tree/main/game/tests/fixtures/skins/swap): the manifest and PNGs sit in the same folder. Its 4 x 4 flat-colour images are test data, not finished textures.*

### The slots

Five surfaces, each with four textures. A slot is named `<surface>.<texture>`.

| Surface | What it covers | One tile covers | Pack-script size |
| --- | --- | --- | --- |
| `mine_wall_rock` | Mine tunnel and room walls | 2.0 m | 1024 x 1024 |
| `cockpit` | Cockpit frame and console surfaces | 0.5 m | 512 x 512 |
| `ship_hull` | Your own ship, seen on its cradle at the home base | 1.0 m | 512 x 512 |
| `base_walls` | Home base walls | 2.0 m | 512 x 512 |
| `base_floor` | Home base floor | 2.0 m | 512 x 512 |

| Texture | What it is |
| --- | --- |
| `albedo` | The colour of the surface, with no shadows or highlights painted in |
| `normal` | Fine bumps and grooves (the usual blue-purple normal map) |
| `roughness` | Grey image: dark is shiny, light is matt |
| `emission` | What glows by itself; black where nothing glows |

A slot left as `""` keeps the default look for that texture. **A pack can fill only some slots**, so a first pack can be one albedo image for the mine wall and nothing else.

For a complete pack covering all currently supported assets, repeat the four suffixes (`albedo`, `normal`, `roughness`, `emission`) for each of the five surface names. For example, `cockpit.albedo` and `base_floor.roughness` are two distinct slots. This is coverage of the available surfaces, not every object in the game.

### How the hull texture is mapped

The ship hull now uses ship-space UVs ([#1905](https://github.com/noless-zz/meltdown/issues/1905)): left to right in the image runs from nose to tail; top to bottom goes from the spine down the right side, under the belly and up the left side. On the wings, top to bottom runs from left wingtip to right. Draw lengthwise panel seams as horizontal lines. A repeat is 1 m in each direction, so the roughly 1.9 m long ship repeats the image about twice along its length. Lines converge near the nose and tail.

The home-base wall and floor mapping fix ([#1954](https://github.com/noless-zz/meltdown/issues/1954)) and mine-wall mapping fix ([#1955](https://github.com/noless-zz/meltdown/issues/1955)) are still open: directional images may be upside down or mirrored on some faces.

### Example: default and a test texture

The following images are real desktop preview captures from the hull-mapping work in [PR #1926](https://github.com/noless-zz/meltdown/pull/1926). They use a diagnostic texture, not an AI-generated skin or a headset screenshot.

![Diagnostic hull texture: dark horizontal lines, a red vertical line and a blue arrow](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skin-hull-test-texture.png)

*Input: a 512 x 512 test image for `ship_hull.albedo`. The lines and arrow make the direction of the mapping visible.*

![Default ship in the preview before and after the hull mapping change](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skin-hull-default-reference.png)

*Default appearance without the test texture. These two captures compare the default pack before and after the mapping change; the original report found only a tiny rendering difference.*

![The diagnostic texture on the ship before and after the hull mapping change](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skin-hull-mapping-before-after.png)

*With the test texture applied: the **top row** shows the old mapping; the **bottom row** shows the corrected mapping. The bottom-left capture is the after example to compare with the default ship above. The bottom-right close-up shows the dark lines running nose to tail. The panel reports the candidate pack's checks; still inspect readability by eye.*

The diagnostic image and captures illustrate how a texture maps onto the hull; they are not a ready-to-install pack. To try your own image, use the naming and packing steps below, then preview and push your pack. The headset appearance of this hull change still needs the owner's check.

### Rules the loader enforces

A pack that breaks any of these is refused with the reason, and the default look stays.

- Files are **PNG**, sitting directly in the pack folder (no sub-folders).
- Every image is **square**, with a **power-of-two** side from **4 to 2048** pixels (256, 512, 1024, 2048 are the useful ones).
- The pack's `id` in `skin.json` is the folder's name; `name` is a non-empty display name.
- Every filled slot names its `file`, `source`, `generator` and `licence`.
- No unknown top-level keys in `skin.json`; the accepted keys are `id`, `name`, `slots` and optional `values`.
- All textures together stay within **64 MiB of texture memory**, counted as below.

### The memory budget

Each texture counts as `side x side x 16 / 3` bytes (uncompressed, with its smaller copies for distance).

| Side | Memory per texture | How many fit in 64 MiB |
| --- | --- | --- |
| 256 | 0.3 MiB | all 20 slots, easily |
| 512 | 1.3 MiB | all 20 slots (27 MiB) |
| 1024 | 5.3 MiB | 12 |
| 2048 | 21.3 MiB | 3 |

At the pack script's default sizes, all 20 textures use about **42.7 MiB** of the 64 MiB budget: four mine-wall maps at 1024, and the other 16 maps at 512. The script resizes images to their target sizes and refuses packs over budget. All twenty slots at 1024 would exceed the budget.

### A minimal `skin.json`

```json
{
	"id": "my-first-skin",
	"name": "My first skin",
	"slots": {
		"mine_wall_rock.albedo": {
			"file": "mine_wall_rock.albedo.png",
			"source": "made on my PC using the project prompt and my own additions",
			"generator": "replace with the actual model and runner",
			"licence": "replace with the applicable output licence"
		},
		"mine_wall_rock.normal": "",
		"mine_wall_rock.roughness": "",
		"mine_wall_rock.emission": ""
	}
}
```

The pack script writes the manifest for you. If editing one by hand, replace the example metadata with truthful details; don't assume a model or its output is CC0. Omitted slots work like `""`. The complete example the tests use is [`game/tests/fixtures/skins/swap`](https://github.com/noless-zz/meltdown/tree/main/game/tests/fixtures/skins/swap), and the shipped pack is [`game/data/skins/default`](https://github.com/noless-zz/meltdown/tree/main/game/data/skins/default). A pack may also carry a `values` block for material settings; see the default pack and loader for the accepted values.

![The actual test pack manifest on GitHub](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skins-fixture-manifest.png)

*Screenshot of the [test manifest](https://github.com/noless-zz/meltdown/blob/main/game/tests/fixtures/skins/swap/skin.json). Each filled slot names a file and its provenance; this fixture reuses the same test images across surfaces.*

## Making the images with a local image model

Images are made on your own PC with a local image model, or made elsewhere and brought in as files. The game and the build never call an image service, and no key goes in the repository. The workbench uses a locally installed ComfyUI; neither the runner nor its model is bundled.

### Generate a pack with the Windows workbench

Install Comfy Desktop, place `sd_xl_base_1.0.safetensors` in its `models\checkpoints` folder, and install Python 3. Start Comfy Desktop and wait for its local server at `http://127.0.0.1:8188`. If it uses another address, update `server` in `tools/skin_workbench.json`. Check the tool and model licences before use.

From the repository folder on Windows:

```powershell
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack rock1
```

The workbench runs the prompt files for all five surfaces, generates albedo images in `%USERPROFILE%\skins\rock1_images`, and builds the pack in `%USERPROFILE%\skins\rock1`. Add `-Slot mine_wall_rock` to regenerate one surface, `-Words "rusty red veins"` to add your own prompt words, or `-Seed 1234` to repeat a run. Existing images in the image folder are also included when the pack is built.

The workbench uses ComfyUI's built-in nodes, including two masked repaint jobs to make image edges tile, and then runs the packer's checks. Its settings, model and output directory are in [`tools/skin_workbench.json`](https://github.com/noless-zz/meltdown/blob/main/tools/skin_workbench.json). The manifest records generation details, including each generated slot's seed. It generates **albedo only**; add normal, roughness or emission images by hand if wanted. Hand-added images are labelled as such with their licence not recorded: record their actual source and licence before contributing a pack.

Preview and transfer are separate steps:

```powershell
powershell -ExecutionPolicy Bypass -File tools\skin_preview.ps1 rock1 -Root $HOME\skins
powershell -ExecutionPolicy Bypass -File tools\push_skin.ps1 $HOME\skins\rock1
```

The preview needs Godot 4; transfer needs adb and a debuggable Quest build. If the workbench cannot reach ComfyUI, cannot find the configured model, or a job fails, it reports the problem and keeps the images already made. See [`docs/skins.md`](https://github.com/noless-zz/meltdown/blob/main/docs/skins.md) for settings and troubleshooting.

The repository has a target-specific prompt file for each supported surface. Each file includes the recommended size, tiling and readability notes, a prompt and a negative prompt:

| Surface | Project prompt |
| --- | --- |
| `mine_wall_rock` | [`mine_wall_rock.md`](https://github.com/noless-zz/meltdown/blob/main/game/data/skin_prompts/mine_wall_rock.md) |
| `cockpit` | [`cockpit.md`](https://github.com/noless-zz/meltdown/blob/main/game/data/skin_prompts/cockpit.md) |
| `ship_hull` | [`ship_hull.md`](https://github.com/noless-zz/meltdown/blob/main/game/data/skin_prompts/ship_hull.md) |
| `base_walls` | [`base_walls.md`](https://github.com/noless-zz/meltdown/blob/main/game/data/skin_prompts/base_walls.md) |
| `base_floor` | [`base_floor.md`](https://github.com/noless-zz/meltdown/blob/main/game/data/skin_prompts/base_floor.md) |

Use those files as the source of truth for current generation instructions. The examples below are starter prompts, not substitutes for the slot-specific readability and sizing notes.

### Surface options and colour variations

![Illustrated examples of five surface patterns in cool slate, weathered copper and neutral stone palettes](https://raw.githubusercontent.com/wiki/noless-zz/meltdown/images/skin-surface-colour-examples.svg)

*These are concept illustrations, not game screenshots, model outputs or installable textures. Each row repeats one simple pattern with three colour treatments so the differences are easy to see. Generated images and their appearance under game lighting will differ.*

The workbench's `-Slot` selects one of the five surfaces. `-Words` appends a phrase to that surface's project prompt; it is guidance to the model, not an exact colour setting. These phrases are starting points for the illustrated palettes:

| `-Slot` | Cool slate | Weathered copper | Neutral stone |
| --- | --- | --- | --- |
| `mine_wall_rock` | `dark slate blue rock, muted grey veins` | `dark brown rock, sparse dull copper veins` | `dark neutral grey rock, muted stone strata` |
| `cockpit` | `dark blue grey brushed metal` | `dark brown brushed metal, dull copper accents` | `dark neutral grey brushed metal` |
| `ship_hull` | `muted blue grey painted hull` | `weathered copper brown painted hull` | `warm neutral grey painted hull` |
| `base_walls` | `muted slate blue grey cladding` | `weathered muted copper brown cladding` | `warm neutral grey cladding` |
| `base_floor` | `dark slate grey concrete` | `dark warm brown concrete` | `neutral grey concrete` |

For example, from the repository folder in PowerShell, generate each cool-slate albedo into the same pack:

```powershell
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack slate1 -Slot mine_wall_rock -Words "dark slate blue rock, muted grey veins" -Seed 1234
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack slate1 -Slot cockpit -Words "dark blue grey brushed metal" -Seed 1234
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack slate1 -Slot ship_hull -Words "muted blue grey painted hull" -Seed 1234
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack slate1 -Slot base_walls -Words "muted slate blue grey cladding" -Seed 1234
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack slate1 -Slot base_floor -Words "dark slate grey concrete" -Seed 1234
```

Each run rebuilds the pack using images already in `slate1_images`, so the five runs accumulate its surfaces. To compare colours without replacing those images, use a different pack id and the matching phrase for each surface. For example, these make two **partial** packs with different mine-wall albedos; repeat for the other surfaces if desired:

```powershell
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack copper1 -Slot mine_wall_rock -Words "dark brown rock, sparse dull copper veins" -Seed 1234
powershell -ExecutionPolicy Bypass -File tools\skin_workbench.ps1 -Pack stone1 -Slot mine_wall_rock -Words "dark neutral grey rock, muted stone strata" -Seed 1234
```

With the same configuration, a seed helps reproduce a run, but changing the words can also change the pattern, not just its colour; model or environment changes can affect results too. Preview each pack using the earlier command with `slate1`, `copper1` or `stone1` in place of `rock1`, then check it on the headset before deciding. Keep mine-wall contrast low enough for hazards, pickups and robots to remain visible.

### Workbench command-line options

These are options for `tools\skin_workbench.ps1`; add them to the workbench command above. Paths marked `path\to\...` are examples and must be replaced with real files or folders.

| Option | Example | Effect |
| --- | --- | --- |
| `-Pack` | `-Pack slate1` | Required pack id and folder name; use letters, digits, `_` or `-`. |
| `-Slot` | `-Slot cockpit` | Generate one named surface; omit it to generate all five. |
| `-Words` | `-Words "dark blue grey brushed metal"` | Append words to each selected surface's prompt. |
| `-Seed` | `-Seed 1234` | Set the first seed; omitted means a random seed per surface. For multiple surfaces the tool advances the seed by 10 per surface. |
| `-Settings` | `-Settings path\to\settings.json` | Use an existing alternate settings JSON instead of the default. |
| `-OutDir` | `-OutDir C:\skin-work` | Set the parent folder for both the images folder and the packed folder. |
| `-Slots` | `-Slots path\to\slots.json` | Use an existing alternate slot-list JSON instead of the game's list; mainly useful for tests. |
| `-Prompts` | `-Prompts path\to\prompts` | Read prompt files from an existing alternate folder instead of the game's folder; mainly useful for tests. |

### A manual local workflow

1. Choose a locally installed image tool and a model whose licence permits your intended use. ComfyUI is the workbench's configured runner; other tools and externally made images can also be used manually. Check the model, tool and any workflow or node licences.
2. Use the output size stated in that surface's prompt file and enable seamless tiling on both axes using the option or workflow supported by your tool. If it has no tiling option, use a seamless-texture workflow and inspect the result manually. Enter the project prompt and, if supported, its negative prompt.
3. Generate several seeds, compare them, and save the best candidate as a PNG. Repeat for the other supported surfaces. Keep the prompt, model/version, tool, seed, source and applicable licence with your working notes.
4. Use a texture tool to derive optional normal and roughness maps from each chosen albedo; export emission separately only where wanted. Check every map repeats cleanly. Do not rely on an image model to produce technically correct normal maps.
5. Name the files `<target>.<texture>.png`, then use the pack script below. It resizes images to the slot sizes, checks seams and total memory, and writes the manifest. Correct any reported problem and run it again.

The screenshots on this page show the existing fixture, game surfaces and the diagnostic hull test above; they are not screenshots of an AI-generated pack. The preview runs on PC as described below, and its automated acceptance step also saves screenshots.

### What makes a texture work in the headset

- **It must tile.** The image repeats edge to edge, so the left edge has to match the right and the top the bottom. Turn on your tool's seamless or tiling option (in ComfyUI, a tiling or circular-padding node or a seamless-texture workflow; in other front ends, the "tiling" switch). Check by placing the image 2 x 2 in any image viewer: no visible seam.
- **Flat, even light.** No shadows, no highlights, no perspective. The game lights the surface itself; baked light looks wrong as you fly past.
- **Calm at speed.** Many small, high-contrast marks rushing through the edge of view are uncomfortable in VR. Prefer large, sparse features, low contrast, and structure that could run along a tunnel (seams, ribs, strata) over busy noise.
- **Dark and readable.** The mine is dark on purpose. Keep albedo in the dark to middle range so robots, pickups, hazards and guide lights still stand out. A pack may not hide them.
- **Sized to the tile.** A wall tile covers 2 m; a cockpit tile covers 0.5 m. A bolt that looks right on the cockpit texture is four times too small on a wall texture.
- **Original work only.** Nothing from the original Descent games or any other game: no names, logos, level textures or look-alike copies.

### Example prompts

These are starter prompts, not the current per-surface project prompts linked above. Use the size and readability guidance in each project prompt; treat these examples as starting points and change the nouns to taste. The negative prompt applies to models that take one.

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

- Use the size in each prompt file: 1024 x 1024 for mine walls and 512 x 512 for the other four targets. The pack script resizes images to these sizes.
- Tiling on for both axes.
- Several seeds per prompt; pick the calmest one, not the most striking.
- Save as PNG. Keep a text file beside the images with the prompt, model and seed for each: the manifest's `source` and `generator` fields need it, and so does [`docs/licences.md`](https://github.com/noless-zz/meltdown/blob/main/docs/licences.md) if a pack is ever added to the repository.

## Build the pack

On Windows, from the main repository folder, place named source PNGs in an images folder and run the pack script. This example writes a pack with id `rust` and display name `Rust`:

```powershell
powershell -ExecutionPolicy Bypass -File tools\make_skin.ps1 my_images\rust_source rust `
  -Name "Rust" `
  -Source "made on my PC from game\data\skin_prompts" `
  -Generator "model name in local runner" `
  -Licence "the model's applicable output licence"
```

The script requires Python 3 and uses only its standard library. It resizes images to the slot sizes, checks tiling and memory, rejects unrecognized PNG filenames and non-PNG files named as slots, and writes `skin.json` only if all checks pass. The pack is written as `my_images\rust` by default, separate from the `my_images\rust_source` input folder. The script refuses to overwrite the input folder, but replaces an existing output pack with the same id when its checks pass. Use real model, source and licence details; PowerShell 5.1 can mishandle double-quote characters inside the metadata text.

The test-fixture screenshot above shows the expected folder layout and manifest. Its tiny flat-colour images are test data, not a finished skin.

## Preview on the PC

From the main repository folder, with Godot 4 on `PATH`, open the preview scene:

```powershell
godot --path game res://view/skin_preview.tscn -- --skin=rust --skin-root=C:\path\to\my_images
```

`--skin` is the pack id; without it, the preview uses `default`. `--skin-root` is the parent folder containing the pack folder; without it, packs are looked up in the build and game storage. Use Left/Right to change views, E to switch normal/emergency mine lighting, T to toggle between the candidate and `default`, and P to show/hide the pass/fail panel. The panel reports loader status, memory against budget, and whether the manifest targets only supported surfaces. The tunnel view includes a fire, pickup and robot so you can check readability. A refused pack shows the reason and the preview falls back to `default`; start with a valid pack for a meaningful before/after comparison.

For a refused candidate, the toggle caption can still say it is showing the candidate even though `default` is active. Check the refusal and the active skin shown in the caption instead of relying on the toggle label.

The preview covers a mine tunnel and room, seated cockpit, ship on its cradle, and home base walls/floor. Mine and cockpit views can show emergency lighting; the base has no emergency lighting in the game. The `skin_preview` acceptance step saves screenshots for each applicable view and lighting, plus the toggle and panel. On a headless runner that cannot draw, the step reports skipped rather than passed.

### Preview screenshot availability

The preview acceptance step writes screenshots during its run, but the CI artifacts checked for the merged preview work ([#1835](https://github.com/noless-zz/meltdown/pull/1835), [#1840](https://github.com/noless-zz/meltdown/pull/1840)) do not publish those image files. The hull comparison above instead comes from the desktop captures attached to [PR #1926](https://github.com/noless-zz/meltdown/pull/1926); it shows a diagnostic test texture, not a headset run or an AI-generated pack.

## Send to the developer build

With a debuggable build that includes the skin features installed and a Quest connected over adb:

```powershell
powershell -ExecutionPolicy Bypass -File tools\push_skin.ps1 my_images\rust
```

The script copies the pack to `user://meltdown_skins/rust` in the app's storage. It needs adb on `PATH`; the build must be debuggable so Android `run-as` can access app storage. If multiple devices are connected, pass `-Serial <adb-serial>`. The script rejects a pack whose id conflicts with a pack shipped in the build. Pushing replaces the existing headset copy of the same id before copying the new files.

Open the developer menu and choose the **Skin** entry. The list includes packs from the build and storage; choose a valid pack to apply it immediately. Invalid packs show their refusal reason and cannot be selected. The selected pack is saved on that developer device; it is not simulation or profile data.

**Build availability:** as checked on 7 December 2026, the `main-latest` tag points to `36e2e7f`, including the merged workbench and hull mapping; its release assets were updated on 7 December. The release's original publication date alone does not identify the build version. Use a debuggable build containing these features for headset transfer, and check the tag and assets if the release has since changed.

## Still planned

The current workbench generates and packs albedo images; preview and headset transfer remain separate commands. Home-base and mine-wall orientation fixes are open ([#1954](https://github.com/noless-zz/meltdown/issues/1954), [#1955](https://github.com/noless-zz/meltdown/issues/1955)). The broader proposal to make more assets skinnable is tracked in [#1945](https://github.com/noless-zz/meltdown/issues/1945); its requirement change is still open ([#1960](https://github.com/noless-zz/meltdown/issues/1960)), so it does not add new slots today. Skins remain developer-only; pilot creation, sharing, and online generation are not part of this feature.

## Where Git LFS comes in

Git LFS is the main repository's rule for media files ([#1621](https://github.com/noless-zz/meltdown/issues/1621)). Its `.gitattributes` tracks the listed media types, including PNGs, through LFS regardless of size; CI also enforces LFS for files over 1 MB. This is not specific to skins. A private pack that is never committed is not subject to the repository's LFS rules. For a pack contributed to the main repository, also record the source, generator and licence in [`docs/licences.md`](https://github.com/noless-zz/meltdown/blob/main/docs/licences.md).
