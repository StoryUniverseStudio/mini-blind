# Mini blind

One adjustable mini blind for Blender, with thin curved slats that tilt, lower and stack.

![A blind that is all the way down, and one that is half raised](images/preview.jpg)

- **Works like a real one:** raise it and the slats stack at the bottom
- **Tilts** either way with one setting
- **Used:** a few slats can have kinks in them
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Mini blind.blend`, or append the **Mini blind** object to your scene. Select it and change the settings in its **Mini blind** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Slats** and **Rails** go with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), and **Cords** with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It hangs down from its origin, which is in the middle of the top. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width | Side to side |
| Height | All the way down |
| Lowered | 0 is fully raised |
| Tilt | 0 is level, and lets in the most light |
| Slat width | Front to back |
| Slat spacing | Between slats |
| Bent slats | Kinks from years of use |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Slats, Rails, Cords | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "blind-1400:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Blind 1400 | 1.40 m × 47 mm × 1.20 m | Down and part open |
| Blind 1400 half raised | 1.40 m × 47 mm × 744 mm | With level slats |
| Blind 1400 closed | 1.40 m × 47 mm × 1.20 m | Tilted shut |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The slats are 1 inch wide, a common size. The rest is an estimate. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Powder coat](https://github.com/StoryUniverseStudio/powder-coat) and [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
