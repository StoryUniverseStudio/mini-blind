# Mini blind: notes for AI agents

One adjustable mini blind for Blender, with thin curved slats that tilt, lower and stack. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Mini blind.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Mini blind.blend", link=False) as (src, dst):
    dst.objects = ["Mini blind"]
blind = dst.objects[0]
bpy.context.scene.collection.objects.link(blind)

modifier = blind.modifiers["Mini blind"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Lowered"]).value = 0.6
getattr(modifier.properties.inputs, ids["Tilt"]).value = -0.8
blind.update_tag()
```

## What to rely on

- **Origin:** the middle of the top. It hangs down along -Z, and the tilt wand is at -X, on the -Y side.
- **Material slots:** `Slats`, `Rails`, `Cords`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The number of slats** depends on the height, so changing it adds or removes some.
- **The pull cord isn't included.**

## Change it

The script is `mini-blind/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it raised, lowered, open and shut, at all three detail levels.
