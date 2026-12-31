# Aged brass

A warm, handled brass material with uneven tarnish and small pits, for Blender and Cycles. Use it for fittings, handles, keys, lamps or instruments.

![Aged brass straps on rosewood](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Aged brass.blend` | 8K, for close-ups |
| `Aged brass - 4K.blend` | 4K |
| `Aged brass - 1K.blend` | 1K, for backgrounds |

Each has the same material, **Aged brass**. Keep the `maps` folder beside the files.

## How to use it

1. Link or append **Aged brass** from one of the files.
2. Give your model a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre. The texture repeats every 34 cm, a size chosen by eye.

[Metal strap](https://github.com/StoryUniverseStudio/metal-strap) is an adjustable strap that already has everything set up.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the brass responds to them. Without them, you get clean brass.

| Attribute | Shows |
|---|---|
| `wear` | Brighter, rubbed edges |
| `cavity` | Dark pits |
| `grime` | Dark tarnish in the corners. [Weathering](https://github.com/StoryUniverseStudio/weathering) can add it around nails |

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and texture sources are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

The 8K images are unchanged apart from their file names. The smaller sizes were made from them. The texture's maker labels it as gold, and its colour is adjusted to brass in the material.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Brass | Metal 048 C | [ambientCG](https://ambientcg.com/a/Metal048C) | Not found there | [8K JPG](https://ambientcg.com/get?file=Metal048C_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.3:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.2:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.1:** adds asset.json, which lists the version and what this needs
- **1.0.0:** first version
