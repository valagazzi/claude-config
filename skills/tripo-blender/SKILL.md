---
name: tripo-blender
description: Make a game character from Tripo (AI 3D) models and Blender - Tripo settings, checking the delivered pieces, joining them without losing detail, rigging, skin weights, animation and export to the game engine, with the mistakes already made written down. Use whenever the user mentions Tripo, a 3D character model, a concept image for a character, rigging, skin weights, a skeleton, Blender scripts, animating a character, attack or idle animations, FBX export, or sends a new model or texture to check, even if they only ask a quick question such as "should I segment it?" or "which texture should I export?".
---

# Tripo and Blender characters

The user designs a character as images, one per piece (head, body, tail, each piece of clothing), generates each piece as a textured model in Tripo, and hands them over. Claude checks them, joins them, rigs the figure, animates it and exports it to the game, all with Blender Python scripts run without the Blender window. The design itself and the image prompts are the `character-design` skill: read it first when a character is new. This skill is the memory of that work: what to ask for, what to do in which order, and what went wrong before.

Who does what:
- **The user:** the images (they want ready-to-paste prompts in English), Tripo generation and texturing, the final say on how it looks.
- **Claude:** the prompts, checking the pieces, joining them, skeleton, weights, animations, export, and review pictures.

## The route

Do the steps in order. Read the reference file for a step before starting it: each one holds the mistakes of that step.

| Step | What happens | Read first |
|---|---|---|
| 1. Design and piece images | Write the prompts; check each image before it goes to Tripo | the `character-design` skill, then `references/concept-and-tripo.md` |
| 2. Tripo | The user generates and textures each piece; answer their questions on settings | `references/concept-and-tripo.md` |
| 3. Join the pieces | Choose the best version of each, place them, hide the joins, prove no detail was lost | `references/assembly.md` |
| 3b. Check the figure | Import, stand it, number its loose pieces, measure | `references/rigging.md` |
| 4. Rig | Skeleton with the standard bone names, weights by rules, saved rest pose | `references/rigging.md` |
| 5. Animate | Moves written as controls, baked, contacts measured | `references/animation.md` |
| 6. Export | FBX, mask, cleaned texture, outline and blink data | `references/export.md` |
| 7. Review | Pictures, one critic round, fixes, notes | below |

The working example of every step is the dragon in `Desktop/Dev/fighting_rpg/Art/Dragon/` (its `README.md` gives the build order, scripts in `build/`, the design and the prompts in `notes.md`). If that folder exists on this machine, copy its scripts for a new character and change the measured numbers; do not start from an empty file. `references/export.md` lists which script does what.

## Rules that hold at every step

**Measure before deciding or claiming.** Joint places, arm length, where a fist lands, how far a tail is curled: read them from the mesh with a script and print them. Every number that was typed by eye in the dragon had to be redone. The same goes for reporting: say "the fist lands 2 cm short" from a printed position, not "the punch connects" from a small picture.

**Change the skeleton and the scripts, not the delivered surface.** A model that arrives in an A-pose, with its mouth open or its palms down is fine: save the skeleton posed the way the moves expect and let the animation code take that pose as rest. Re-posing or re-sculpting the mesh loses Tripo's surface and has to be redone for every new delivery. The one exception so far is a tail modelled curled: that is straightened in the mesh by script.

**Keep bone names and move names the same for every character.** The moves and the game code are written against those names, so a new character with the same names works in the game without touching the game.

**Never overwrite a file the user approved, and keep the previous route runnable.** Each script either writes a new output file or says at its top that it is applied once. Old models stay beside the new one until the user says otherwise, so a swap can be undone.

**Check with numbers first, pictures last.** Pictures cost a lot of context. Print positions, angles and counts while working; render few, small pictures only to judge how something looks, at the end of a change. When a picture is needed, use close views of the part in a real pose (fist, face, cloth in a kick): a full-body T-pose hides most defects.

**A limitation is a problem to solve.** The user's bar is excellence. "No blinking" or "the fist does not close" is not a note for the report: find the way (shader-drawn lids, a solver for the thumb). The one thing that is not Claude's to solve is a fault of the generated piece itself: see the next rule.

**A fault of a delivered model goes back to the user. Never repair it here.** (User, 23 December 2026: "If it's a problem of the model, never try to fix it yourself. Let me know and I will re-create it.") When something looks wrong, first find out whose it is: measure the delivered mesh at rest, then a plain pose on the rig, then the move. If the cause is the piece (its shape, its proportions against the body, a side that was never modelled such as an open palm, fused fingers, its texture), do not sculpt, stretch, patch or repaint it: tell the user what is wrong with the measured numbers and what the new piece must have, and they make it again in Tripo. That takes them minutes; the repairs took hours and looked worse. Placing a piece (move, turn, one scale) is assembly. Anything more than that is a repair: if a piece cannot be worn without it, say so and give the number, do not hide it in a script.

## Review

1. Render the move sheets and close-ups from the game engine, not only from Blender: the engine's shader and import change the result.
2. Start one fresh critic agent. Give it the pictures and, if there is one, the concept image, never your own opinion. Describe the costume and the carried pose exactly as modelled (a front panel with bare thighs is not "a skirt", wings carried half open are not "folded"): three reviewers reported the design itself as blockers when the brief used the loose words. Give it stills in the fight pose, not the rest pose, and name what is out of scope (rules of the fight, stage, effects). Ask: "does this look made by a professional studio, and what gives away that it was not?" Ask it to tag each defect as rig, animation, shader or model.
3. Fix what is yours to fix, most damaging first. At most two critic rounds per change: the user asked for the loop to end. Write what stays open, and why, in the project notes. Defects tagged model go to the user (rule above).
4. The user finds things in real play that still pictures pass (an arm going through the chest was found that way). Rebuild the game so they can play it, and take their report over the pictures.

## Writing down what is learned

This skill only helps if it stays true. Whenever a step goes wrong, the user corrects an approach, or something new turns out to work:

1. Add it to the matching file in `~/claude-config/skills/tripo-blender/references/`, as one item: do this or avoid that, because of what happened. Put it where the next reader will meet it before making the same mistake.
2. If it replaces an older item, rewrite that item. Do not leave two rules that disagree.
3. Keep project facts (this character's measurements, file names, dates) in the project's own notes, not here. Here goes only what will be true for the next character.
4. Tell the user in one line that the skill was updated. Commit the config repo only when they ask.
