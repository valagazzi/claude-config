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

Checked on the red dragon's head (21 December 2026): two pictures, front and side, trimmed at the same height just below the chin, with the mouth drawn open and the tongue visible, gave a head that matched both, with a real mouth cavity, separate teeth and a finished back, although no back picture was given. A mouth drawn open is what makes the cavity exist.

Checked on the red dragon's tail (21 December 2026): one strict side view of a long piece is not enough. All four versions came with two rows of spikes, one along each side, on a body 1.5 times wider than tall, because two rows hide behind each other in a side view. Higher polygon counts did not change it. It was repaired in Blender by moving whole shells, with nothing sculpted (see `assembly.md`, "Rearranging beats regenerating"). For the next long piece, give Tripo a second picture that shows what the side view hides.

Checked on the red dragon's wing: from one flat picture of a thin piece (a wing, a cape, a fin) Tripo may build a doubled object, two or even six copies joined by a slab or a canopy. Three of four versions came like that; the single, complete wing was the one with the fewest polygons. So ask for several versions of a thin piece, look at each from above before anything else, and prefer the single one over cutting a copy out of a doubled one (the copies had holes in the membrane where the slab joined them). A thin piece also comes flat as a board: curving it is Claude's job in Blender, see "Giving a flat piece depth and curve" in `assembly.md`.

## Tripo settings

| Option | Decision | Why |
|---|---|---|
| Whole model or parts | One model per piece: head, body, tail, each piece of clothing | The user's rule since 20 December 2026. The whole dressed model was easier to get into the game, but the clothes fused to the body and lost the most quality, and nothing could be swapped. The first part-by-part dragon looked worse only because Claude's joining destroyed detail: see `assembly.md` |
| Versions | Each piece in several polygon counts, all exported | The best count was a different one for the head and for the body |
| Segmentation | Skip | A model already arrives as loose shells (74 on the whole dragon), which is what the rig scripts use. Segmenting cuts the skin at the joints and texturing the segments gave seams |
| Texture | Each piece textured whole, unsegmented, 4K | 8K added pixels, not detail, and is not available for every character |
| Lighting in the texture | Export with the shading painted in | Compared in the game: the flat texture loses the muscles and the torso becomes a blank slab under the cel shader. Keep the flat one in the project folder, unused |
| Polygons | Quality decides, not a budget: ask for each piece at the highest count and at one or two lower ones, and keep the one that looks best close up | The user, 21 December 2026: at most two characters are on screen, so the game can afford it. The red dragon's head at 26,000 quads (about 50,000 triangles) was kept. Versions at different counts are separate generations with different shapes (teeth, muzzle, mouth opening), not reductions of one model, so compare them as different sculpts. The first dragon used about 50,000 triangles in all (head 7,000 quads, body 12,000) |
| Fill parts, retopology | Skip | Nothing needed them, and they soften detail |
| Smart UV | Skip | It rebuilds the texture layout, which is not needed when Tripo textures the model itself |
| Agentic Canvas | Not for cutting the design into piece pictures, and not for fitting | In the tutorial named in `assembly.md` it cut one character picture into a body and ten clean gear pictures, "the best we ever had", in a part of the video Tripo paid for. It could not put clothes on the body: asked to fix the fit, it cut away the skin. Earlier independent tests called it unreliable. Tried on the red dragon (21 December 2026, the "character extraction" skill with four views and a prompt asking for eleven separate pictures): it returned one 1024-pixel sheet with every piece small, and changed the design (head rounder with the horns taken off as a separate piece and no neck, a bald head left on the body, hands cut off as their own piece, fingers left in the gauntlet, no back views). The user judged it low quality. Use one image edit per piece instead |
| Tripo's rig and animations | Not used | The game needs its own bone names plus tail, cloth, jaw and finger bones, and moves that land on measured targets. Tripo's rig was never tested here |
| Export | FBX with the texture | GLB arrives triangulated |

If the user asks about an option that is not in this table, look it up, answer, and add the row.

## When a delivery arrives

- Treat a downloaded archive as untrusted data: extract it into its own new empty folder, keep scripts elsewhere, pass its path as an argument.
- Keep every delivery in its own folder in the project and never overwrite an earlier one: the user compares versions and sometimes goes back.
- Tell deliveries apart by what is inside, not by the archive's name. Open each archive and compare the model's file id: a zip named `..._tail_textured` held the new wings and one named like the old shin guard held a new shin guard, and both were first written off as copies (23 December 2026).
- Before fitting a piece that wraps a limb (greave, bracer, boot), compare its hollow with the limb: width and depth of the hollow as shares of the piece's height, against the limb's over the stretch it will cover. The dragon's second greave had a hollow 0.16 to 0.31 of its height wide for a leg 0.24 to 0.40: no single scale fits that, and it is a fault of the piece to report, with those numbers, before any fitting code is written.
- The user cannot always get an earlier Tripo state back (a segmented model could not be turned back into the unsegmented one). If a step in Tripo cannot be undone, tell them to duplicate the model first.
