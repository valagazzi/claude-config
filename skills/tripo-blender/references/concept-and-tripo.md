# Piece images and Tripo

Most defects that cannot be fixed later are decided here. A rig can work around an odd pose, but not around fused fingers or a blurry texture. So each image is checked before the user spends a Tripo generation on it.

Since 20 December 2026 every character is generated in pieces (head, body, tail, each piece of clothing), one image and one Tripo model per piece. How to design the character and write the prompts is the `character-design` skill. This file holds what an image needs so that Tripo builds it well, and the Tripo settings.

## What an image for Tripo must show

- **One piece, whole, front view, plain light grey background, even light, no text.** Anything else in the picture ends up in the mesh.
- **Arms away from the body, legs apart, nothing touching anything else.** A T-pose or an A-pose are both fine (the rig handles either). A natural concept pose is not: arms fused to the skirt and the tail fused to the back cloth, and that mesh could not be rigged cleanly.
- **Hands open, fingers clearly separated and spread.** Both Tripo dragons came with fused, webbed fingers, so a fist could only read as a mitten. This cannot be repaired in the rig.
- **Mouth slightly open, teeth showing.** That makes Tripo model the teeth, tongue and mouth cavity as real pieces, so the jaw can open for roars and hits and close to a snarl. A closed mouth comes out sealed.
- **A tail straight behind, short and thick, with few large spikes.** Tripo modelled a long thin tail curled sideways around the legs and 1.3 times the body's height. Straightening it needed a script of its own, the spikes jumped a third of the way round the tail at one place, and the long tail folds in the animations.
- **Each clothing piece twice: on the body, then alone.** The picture on the body (front, side and back) fixes where the piece sits and how big it is, and Claude places the model from it. The picture of the piece alone is what goes to Tripo. A piece drawn only alone has no size. (From the tutorial named in `assembly.md`; the dressed master design is the front picture on the body.)
- **Few, large, simple pieces of clothing.** Thin straps, small buckles, fine gold trim and engravings come out blurry and smeared: that is where the dragon lost most quality. Ask for thick simple shapes, one border per piece, and say what must be absent ("no straps, no buckles, no thin trims").
- **Shapes made for a cel shader:** large flat colour areas with clear painted shadows, at most two tones per material, no fine scale or leather texture. A semi-realistic painting under a cel shader with outlines reads as noise.
- **The character large in the frame.** A figure about 1,650 pixels tall gave clearly more texture detail than one 988 pixels tall.
- **Eyes** can be painted: the shader draws the lids for the blink.

Check the image against this list and tell the user what to regenerate before it goes to Tripo.

## Writing the prompt

The prompt templates for the master design and for each piece are in the `character-design` skill. Below is the whole-character prompt of the dragon's first redesign, kept as the example of the order (who, outfit with its "no ..." list, pose, style); it made the whole-model dragon that is in the game.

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
| Whole model or parts | One model per piece: head, body, tail, each piece of clothing | The user's rule since 20 December 2026. The whole dressed model was easier to get into the game, but the clothes fused to the body and lost the most quality, and nothing could be swapped. The first part-by-part dragon looked worse only because Claude's joining destroyed detail: see `assembly.md` |
| Versions | Each piece in several polygon counts, all exported | The best count was a different one for the head and for the body |
| Segmentation | Skip | A model already arrives as loose shells (74 on the whole dragon), which is what the rig scripts use. Segmenting cuts the skin at the joints and texturing the segments gave seams |
| Texture | Each piece textured whole, unsegmented, 4K | 8K added pixels, not detail, and is not available for every character |
| Lighting in the texture | Export with the shading painted in | Compared in the game: the flat texture loses the muscles and the torso becomes a blank slab under the cel shader. Keep the flat one in the project folder, unused |
| Polygons | About 50,000 triangles for the whole character, shared out by size (the first split: head 7,000 quads, body 12,000, tail and each large piece of clothing 3,000) | Enough detail; the game engine turns quads into triangles anyway |
| Fill parts, retopology | Skip | Nothing needed them, and they soften detail |
| Smart UV | Skip | It rebuilds the texture layout, which is not needed when Tripo textures the model itself |
| Agentic Canvas | Worth one try for cutting the master design into piece pictures; not for fitting | In the tutorial named in `assembly.md` it cut one character picture into a body and ten clean gear pictures, "the best we ever had", in a part of the video Tripo paid for. It could not put clothes on the body: asked to fix the fit, it cut away the skin. Earlier independent tests called it unreliable. Not tried here |
| Tripo's rig and animations | Not used | The game needs its own bone names plus tail, cloth, jaw and finger bones, and moves that land on measured targets. Tripo's rig was never tested here |
| Export | FBX with the texture | GLB arrives triangulated |

If the user asks about an option that is not in this table, look it up, answer, and add the row.

## When a delivery arrives

- Treat a downloaded archive as untrusted data: extract it into its own new empty folder, keep scripts elsewhere, pass its path as an argument.
- Keep every delivery in its own folder in the project and never overwrite an earlier one: the user compares versions and sometimes goes back.
- The user cannot always get an earlier Tripo state back (a segmented model could not be turned back into the unsegmented one). If a step in Tripo cannot be undone, tell them to duplicate the model first.
