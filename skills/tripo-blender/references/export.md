# Export to the game

Example (red dragon, in the game's repo): `Art/Dragon/scripts/export.py`, run by `to_game.sh`. It changes nothing in the .blend: it writes the model, the moves and the textures into the game's character folder.

## A character built from pieces

- **Leave out the faces flagged as hidden** (skin under armour, ends that stand inside another piece) in memory only; the working file keeps them for the next skin.
- **One colour texture per piece,** copied as delivered. Pieces that are mirrored share one.
- **Model and moves in two files:** the mesh on its skeleton once, and the skeleton alone with every move in one long clip. A change to a move then exports in a minute, and the model's import settings are never touched by it.
- **A text file beside the clip is the contract with the game:** one line per move (name, first frame, length, loops) and then every number the game needs to land the blows (see `animation.md`, "Blows the rules stop or delay"). The game's setup script reads it; nobody types frame numbers into the engine.
- **Keep bone scale and place curves** when the rig uses them (sliding plates, a squeezed membrane), and say so in the engine's import settings.
- **Compare bone places in the engine with Blender by number after every export** (a script on each side writes them for a few frames of every move). The dragon's check compares 10,449 bone places and reports the furthest off (0.1 mm).

## What a cel-shaded character with painted eyes needs besides the mesh

(The first dragon. Its scripts were deleted with it; the list is kept for the next character that is shaded this way.)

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

## Which script does what (red dragon, `Art/Dragon/scripts` in the game's repo)

| Script | Purpose |
|---|---|
| `assemble.py`, `assembly_check.py` | Join the delivered pieces into one figure, no skeleton; print the proof numbers |
| `rig.py` with `body_rig`, `hand_rig`, `face_rig`, `tail_rig`, `wing_rig`, `skirt_rig` | Skeleton and weights, one module per part, each with its own check |
| `figure.py`, `motion.py`, `follow.py`, `poses.py`, `measure.py` | Pose and measure the figure without Blender: controls, inverse kinematics, followers (tail, wings, cloth) |
| `moves.py`, `aim.py` | Every move as key poses; the joint solve that puts each striker on its mark near, far and half way |
| `tables.py` | The numbers the game needs to land blows the rules stop or delay |
| `motion_check.py`, `strip_render.py` | Parts cutting through each other in sight, per move; a sheet of frames of one move |
| `bake.py`, `export.py`, `export_check.py`, `to_game.sh` | Bake every move onto the rig, write the game's files, compare with the engine |

Write the run order and every measured number in the character's `notes.md`, with the date and the user's decisions. A chat was lost once; the notes are what survives.
