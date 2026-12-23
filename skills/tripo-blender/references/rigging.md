# Checking the model and rigging it

Example (red dragon, in the game's repo): `Art/Dragon/scripts/rig.py` and its six modules (`body_rig`, `hand_rig`, `face_rig`, `tail_rig`, `wing_rig`, `skirt_rig`), each with a check script and a hand-over note in `Art/Dragon/handover`. The sections on one whole Tripo model (loose pieces, a curled tail, a rest pose the moves do not expect) come from the first dragon, whose scripts were deleted with it.

## Running Blender

- Without the window: `blender -b [file.blend] --python script.py -- arguments`, and in the script `sys.argv[sys.argv.index('--') + 1:]`.
- A script that imports a model starts from `bpy.ops.wm.read_factory_settings(use_empty=True)`.
- Inside Python use `C:/...` paths with forward slashes. Git Bash turns `/tmp/...` and `/c/...` into Windows paths only for command arguments, not inside a script.
- Send the output to a log file and search it for `Error` and `Traceback` before running the next script. A script that failed to save went unnoticed because only the first lines of the log were read, and the next script then failed with a confusing error.
- A helper script copied outside the scripts folder cannot import the project's modules: add the scripts folder to `sys.path`.
- After an import, bake the object's transform into the mesh (`data.transform(matrix_world)`), so every later number is in model space.

## Standing the model

Exports are not consistent (one arrived turned 90 degrees), so place each one by measurement, never by assumption:

- Convention: he faces -Y, his left is +X, Z is up, feet on the floor at z = 0, the pelvis over the origin.
- Scale to the height the animations were written for, and fix the engine's import scale once (game height / model height). Keep both when the mesh changes, so reach stays the same.

## First look: what to count and measure

1. **Loose pieces.** Label every connected piece (a face attribute with its rank by size) and print each one's extent and colour. On the dragon the biggest piece was the skin and the others were armour plates, straps, cloth panels, teeth, tongue, eyes and tail spikes. This list replaces segmentation: write down which number is what.
2. **Rig blockers:** arm angle below level, palms facing down or forward, mouth open or shut, fingers separated or fused, tail curled or straight and how long.
3. **Joint places from the mesh:** shoulder, elbow, wrist, each finger joint, hip, knee, ankle, jaw hinge, eye centres. Cut the mesh in slices across a limb and take the middle of each slice. Two measuring mistakes to avoid: taking the main direction of "everything on the left side" picked a vertical axis because the feet were included, and taking the wrist from the end of the bracer was wrong because the bracer had a hand plate.
4. **Compare limb lengths with the body the moves were written for.** The redesigned dragon's arm was 15% shorter (shoulder to wrist 0.224 against 0.262), which made half the moves report hands out of reach until the animation code scaled the gestures.

## A tail modelled curled

Straighten it in the mesh, once, by script:
- Find the tail's middle line (distance along the surface from the tip, cut into slices, middle of each slice), give every point its place along and around that line, and lay the line out again straight behind him.
- Tripo puts the spikes on the outside of every curl, so along the straightened tail the spike row jumps around the tail at one place. Turn the spikes to stand exactly upright, spread the skin's turn over the tail's length (otherwise the skin is wrung at the jump), measure along the middle line rather than along the surface, and set each spike down on the skin where it now stands.
- Store the result on the mesh (each point's place along the tail, the joint points), so the rig script reads it instead of measuring again.
- Look at it from the side, from above and from behind before going on.

## Skeleton

- Use the same bone names as the earlier characters (80 on the dragon: body, five fingers per hand, jaw, eyes, eight tail bones, cloth chains, hip plates, shoulder plates). Moves and game code depend on the names.
- Enter joints as a table of measured points in the script. One table, one place to correct.
- In the game engine import the rig as Generic. Humanoid converts every pose and has no place for a tail.

## Weights

Blender's automatic weights are the start, never the result.

- The upper arm's turn about its own length belongs at the shoulder end. Spread evenly down the whole upper arm (10 % to 90 % of its length) it wrings the biceps like a cloth as soon as a guard or a crouch turns the arm by 60 degrees, and on a thick painted arm that reads as a broken model. Let the twist bones take it up over the first 40 % and keep the biceps rigid on the bone. Before blaming the mesh for a twisted muscle, measure the rest mesh's cross-sections and render one plain bend with no twist: the dragon's arm was sound.

- They fail at the model's real size: scale the model by 10, apply, parent with automatic weights, scale back. Run them on the skin piece alone.
- Then overrule them with plain rules, because the automatic result is wrong in the same places every time:
  - Nothing crosses the middle of the body; copy left to right.
  - The head moves only with Head and Jaw. The jaw takes only what lies under the mouth line seen from the hinge: automatic weights gave the jaw most of the snout, so opening the mouth tilted the face.
  - The tail moves only with tail bones, by each point's place along the tail; no leg weight at its root.
  - Fingers by the nearest joint line, not automatic. The knuckle lies about 1 cm behind the web between the fingers.
  - Skin under a bracer, shin guard or belt follows that armour's bone, or it pokes through when the limb bends.
- Every other piece gets one of a few rules by what it is: rigid on one bone (armour, teeth, eyes, claws), hanging on a chain of two or three bones (cloth, blended where panels meet so it never tears), or "bends with the skin under it" (straps, anything that must stretch). Print which rule each piece got and read the list.
- Small scraps of skin under straps must take the body's weights, or they shoot out as needles in motion.
- Check that no vertex is left without a bone, and that every bone that should carry weight does.

## A rest pose the moves do not expect

Leave the mesh alone. Pose the skeleton the way the moves are written (arms level, palms forward, mouth shut, shoulder plates raised with the arms) and save the file in that pose. The animation code reads the saved pose as the rest and keeps the modelled one only for baking. A rig saved unposed then behaves as before, so old characters still work.

Check afterwards that the saved pose is symmetric left to right and that the finger order is right (thumb up, index above little finger).
