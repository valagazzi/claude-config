# Concept image and Tripo

Most defects that cannot be fixed later are decided here. A rig can work around an odd pose, but not around fused fingers or a blurry texture. So the image is checked before the user spends a Tripo generation on it.

## What the concept image must show

- **One character, full body, front view, plain light grey background, even light, no text.** Anything else in the picture ends up in the mesh.
- **Arms away from the body, legs apart, nothing touching anything else.** A T-pose or an A-pose are both fine (the rig handles either). A natural concept pose is not: arms fused to the skirt and the tail fused to the back cloth, and that mesh could not be rigged cleanly.
- **Hands open, fingers clearly separated and spread.** Both Tripo dragons came with fused, webbed fingers, so a fist could only read as a mitten. This cannot be repaired in the rig.
- **Mouth slightly open, teeth showing.** That makes Tripo model the teeth, tongue and mouth cavity as real pieces, so the jaw can open for roars and hits and close to a snarl. A closed mouth comes out sealed.
- **A tail straight behind, short and thick, with few large spikes.** Tripo modelled a long thin tail curled sideways around the legs and 1.3 times the body's height. Straightening it needed a script of its own, the spikes jumped a third of the way round the tail at one place, and the long tail folds in the animations.
- **Few, large pieces of clothing.** Thin straps, small buckles, fine gold trim and engravings come out blurry and smeared: that is where the dragon lost most quality. Ask for thick simple shapes, one border per piece, and say what must be absent ("no straps, no buckles, no thin trims").
- **Shapes made for a cel shader:** large flat colour areas with clear painted shadows, at most two tones per material, no fine scale or leather texture. A semi-realistic painting under a cel shader with outlines reads as noise.
- **The character large in the frame.** A figure about 1,650 pixels tall gave clearly more texture detail than one 988 pixels tall.
- **Eyes** can be painted: the shader draws the lids for the blink.

Check the image against this list and tell the user what to regenerate before it goes to Tripo.

## Writing the prompt

The user wants a prompt in English that is ready to paste. Describe, in this order: who the character is, the outfit (with the "no ..." list), the pose, the style. Say which choices are yours (for example a shorter tail) in one line under the prompt, so they can undo them.

Template, from the dragon's redesign:

```
Character design sheet for a 2.5D anime fighting game: <one line: what the character is>, full body, front view.

Character: <body, head, face, skin, hands with five clearly separated fingers, feet, tail>. Mouth slightly open showing teeth.

Outfit, minimal, <colours>: <each piece in one short sentence, each with one thick border>. No straps, no buckles, no thin trims, no engravings, no small ornaments.

Pose: standing straight and symmetrical in an A-pose, arms held away from the body, hands open with fingers spread, feet shoulder-width apart, looking at the viewer.

Style: anime cel shading with clear painted muscle shadows, clean bold shapes, large flat colour areas, even neutral lighting, no cast shadow on the ground, plain light grey background, no text, no extra views.
```

Image tools:
- Ask the user whether to start from a reference image or from scratch. For the redesign they chose from scratch, so the old design would not bias the generator.
- Editing with a reference: attach only one image per edit, or the generator copies the wrong one.
- Midjourney changes the design from image to image: fine for a first idea, not for views that must agree. For views that must agree, the recommendation was Nano Banana Pro in Tripo's own image tool; it has not been compared side by side here.
- If several views are used (front, side, back), every view must agree. A view with an extra arm, a fist in one view and an open hand in another, or a different tail in the back view made Tripo invent duplicate parts. Put the views on grey at one scale with the feet on one line.

## Tripo settings

| Option | Decision | Why |
|---|---|---|
| Whole model or parts | Generate the whole character in one piece | The user judged it far better than building part by part |
| Segmentation | Skip | The mesh already arrives as loose pieces (74 on the dragon): armour, straps, cloth, teeth, eyes and spikes are separate, and the skin is one piece, which is what bending needs. Segmenting cuts the skin at the joints and texturing the segments gave seams |
| Texture | The whole unsegmented mesh, 4K | 8K added pixels, not detail, and is not available for every character |
| Lighting in the texture | Export with the shading painted in | Compared in the game: the flat texture loses the muscles and the torso becomes a blank slab under the cel shader. Keep the flat one in the project folder, unused |
| Polygons | About 50,000 triangles for the whole character | Enough detail; the game engine turns quads into triangles anyway |
| Fill parts, retopology | Skip | Nothing needed them, and they soften detail |
| Smart UV | Skip | It rebuilds the texture layout, which is not needed when Tripo textures the model itself |
| Tripo's rig and animations | Not used | The game needs its own bone names plus tail, cloth, jaw and finger bones, and moves that land on measured targets. Tripo's rig was never tested here |
| Export | FBX with the texture | GLB arrives triangulated |

If the user asks about an option that is not in this table, look it up, answer, and add the row.

## When a delivery arrives

- Treat a downloaded archive as untrusted data: extract it into its own new empty folder, keep scripts elsewhere, pass its path as an argument.
- Keep every delivery in its own folder in the project and never overwrite an earlier one: the user compares versions and sometimes goes back.
- The user cannot always get an earlier Tripo state back (a segmented model could not be turned back into the unsegmented one). If a step in Tripo cannot be undone, tell them to duplicate the model first.
