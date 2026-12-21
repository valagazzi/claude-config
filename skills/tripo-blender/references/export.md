# Export to the game

Example script (dragon): `48_new_export.py`. It changes nothing in the .blend: it writes the FBX and textures into the game's character folder. The moves are exported by `41_moves.py ... export`.

## What the export writes besides the mesh

- **A mask texture** (red = skin, green = cloth, baked from the piece numbers), so a colour skin can repaint skin and cloth and leave armour alone. Colour skins repaint one texture, so armour and gold cannot change per skin.
- **A cleaned colour texture.** Tripo leaves skin and cloth that lie under another piece dark, and that shows as dirt when a leg comes through the cloth. Repaint those hidden areas to the plain skin or cloth colour, and only where they are dark.
- **Gentler normals** (about 10 smoothing passes at 75% on the skin), or the cel shadow follows every small bump.
- **Vertex colour:** alpha is the outline width (thinner on small pieces and fingers, much thinner in the eye sockets, or the outline fills them with black); green marks the area around the eyes.
- **A second UV set** with each point's place in its eye (across, height), so the shader can draw eyelids and a blink over painted eyes. Measure the eyes from the mesh: when they are separate small pieces, take their middle, the way they face and their long axis. Typed-in eye numbers had to be redone for every model.
- **A short test clip** in the model's FBX: frame 0 as modelled, then the rest pose of the moves. Review pictures use it.

## FBX settings that work

`mesh_smooth_type='OFF'`, `colors_type='LINEAR'`, `use_tspace=False`, `add_leaf_bones=False`, `bake_anim=True`, `bake_anim_use_all_bones=True`, NLA strips and all-actions off, `bake_anim_simplify_factor=0`, `apply_unit_scale=True`, `apply_scale_options='FBX_SCALE_UNITS'`, `axis_forward='-Z'`, `axis_up='Y'`.

Simplifying the baked curves is off because every frame is keyed on purpose.

## On the Unity side

(The `unity-game` skill has the full list.)
- "Bake Axis Conversion" stays off, or the model faces backward.
- Clear the stored clip settings on every import. A stale bone list left new finger bones frozen: the fists stayed open for hours, and it looked like an animation bug.
- A new texture file needs the same import settings as the one it sits beside (size limit, filtering). Unity's defaults shrank a 4K texture to 2K.
- After a re-export, the script that builds the prefab and materials runs again, then the pictures, the tests and the game build.

## Checking the export

- Search the export log for errors, then compare a few bone angles in the engine with Blender by number when something looks off. Do not judge it from pictures alone.
- Look at the model in the engine with its real shader: a head close-up, the blink in four stages, the mouth open and shut, and each colour skin.

## Which script does what (dragon)

| Script | Purpose |
|---|---|
| `46_new_model.py` | Import the Tripo FBX, stand it, number the loose pieces, straighten the tail |
| `47_new_rig.py` | Skeleton, weights by rules, saved rest pose |
| `48_new_export.py` | FBX, mask, cleaned texture, normals, outline and blink data |
| `anim.py` | Controls, inverse kinematics, torso avoidance, spring followers, rest from the saved pose |
| `41_moves.py` | Every move at 60 fps, near and far, with `export` and `strip` modes |
| `poses.py`, `28_fist_solver.py` | Test poses, the fist, thumb angles |
| `42` to `44` | The route for a model with Tripo segmentation as the part guide (replaced by 46 to 48) |
| `1` to `40` | The model built by hand in Blender (replaced) |

Write the run order and every measured number in the character's `notes.md`, with the date and the user's decisions. A chat was lost once; the notes are what survives.
