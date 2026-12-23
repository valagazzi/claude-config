# Joining the pieces

A character arrives as separate models: head, body, tail, each piece of clothing (the `character-design` skill says why). Claude joins them into one figure. The danger is named by the user: "you need to be really careful with your modeling and sculpting, since you can end up killing all the details." It happened on the first dragon, and the user saw it at once.

## What killed detail before

- **Smoothing the area of a join.** Blending the neck into the chest smoothed away the neck tendons, the collarbones and the breastbone line. They had to be modelled again by hand and never looked as good as Tripo's.
- **Rebuilding a piece "cleaner".** The cloth panels were rebuilt as plain sheets, which removed their hems and borders.
- **Reshaping a piece to fit its neighbour.** The neck was narrowed 17% to meet the head, and later had to be made thicker again.
- **Copying detail back from Tripo's high-detail version.** It did not work: the two versions of the same piece differed in shape by 3 to 8 mm, so the detail landed in the wrong place.

The common cause: treating the delivered surface as raw material. It is the finished surface. Claude's own modelling is always plainer than what Tripo delivered.

## Rules

**Do not weld what the design covers.** Pieces stay separate objects that overlap under their cover (a collar over head and body, a sash over the trouser top). No seam is visible, so nothing needs blending. Weld two skins into one only when the join is in plain view and bends, and say so to the user first: that is a design problem to solve in the design.

**Fit with whole-piece moves.** Place a piece by moving, turning and scaling it as a whole. If it still does not fit (a waistband wider than the waist), bend it with a lattice or another smooth falloff over the whole piece: that keeps every bump of the surface. (The lattice fit is the plan for the second dragon; not tested yet.)

**Never on a visible surface:** smoothing, relaxing, remeshing, decimating, shrink-wrapping, sculpt brushes, or rebuilding by hand. They are allowed only on surface that ends up hidden.

**Recolour a texture texel by texel, never by flat fill.** Tripo paints what no picture showed (the inner thigh between a front and a back view) as a dark smear of the wrong colour. A flat fill of the right colour looked blocky and lost the shading. What worked on the red dragon (21 December 2026): map each texel to its 3D point, find the wrong band on the surface, smooth its edges, and move each texel to the right palette by its own brightness, at the texture's full size, saved as PNG. A missing part (a heel claw) is a copy of a loose shell Tripo already made (a toe claw), sunk into the surface.

**Keep every piece unassembled, for skins.** Characters will have skins, and the first design is only the base skin (user, 21 December 2026). After joining, nothing that went into the character is deleted: each approved piece keeps its picture or pictures, its Tripo delivery exactly as it arrived (FBX and texture, in its own folder), and its place as a separate object in the working file. The joined character is a new file made by script from those pieces, so a skin can swap one piece (other trousers, another head, new gauntlets) and be rebuilt without touching the rest. The rule against keeping failed assets covers rejected tries only, never an approved piece.

**Hide the skin under clothing, per outfit.** Skin under clothing pokes through as soon as the character moves. Keep the whole body in the working file and record, for each clothing piece, which skin it covers (with a margin under the piece's edge); at export, leave out the skin covered by the pieces that outfit wears. A body that is cut once for one outfit cannot wear another.

**Keep the texture layout.** Each piece comes with its own texture. Anything that changes the mesh's faces on a visible area (remesh, decimate, a new unwrap) loses it. Cutting away hidden faces is safe.

**Scale to the master design, not to a piece's own drawing.** The first head was drawn 16% of the height wide where the design had 14%, Tripo followed the drawing, and the head had to be scaled to 88% after the user said it looked too big. Measure each piece's size against the master image before joining.

**Mirror only rigid pieces.** A shoulder plate with one bad side can be made from its good side. Skin and cloth are kept as delivered.

**Match colours by measuring.** If the white of the head and the white of the body differ, measure the mean colour on both sides of the join and shift one texture as a whole. Do not repaint. (Not tested yet.)

## Putting clothes on the body

- A closed piece round a limb (a greave that is a tube) is fitted by its two openings, and the limb inside it is hidden whole (flag those faces; the export leaves them out). Asking for clear skin all the way through a thick-walled piece made it twice as wide as it needed to be. Do not hide the piece's own faces that lie in the limb: with the limb gone they are what is seen.
- Wings can come as one mesh for the pair, standing as they would on the back, with a single-sheet membrane. Use one wing and mirror it, and keep the way it faces: find the hollow side and compare it with the user's side and front views before placing it. (The dragon's pair curves forward to embrace him; it was first put on turned half round, curving away behind him, and the user had to say so.) Sweep it back about its root only as far as the arms need in the T-pose, by a scan that prints the gap to arm, gauntlet, skirt and tail. A single sheet has no thickness: a tool that finds the spars by thickness must test for "sheet present" apart from "thick", and the shader must draw both sides.

From the tutorial "Stop Asking AI for Whole Characters" (channel Can It Code?, https://www.youtube.com/watch?v=Egd30KnU6O4), which dresses two heroes in eight separate Tripo pieces each with code written by Claude. Read from its transcript on 21 December 2026; none of it is tested here yet. When it is, rewrite this section with what held.

A clothing model from Tripo "is not clothes yet: it doesn't know where the body is". The code does three things to each piece, in this order:

1. **Place it.** Position and size come from the drawing of the piece on the body (front, side and back), not from guessing: the drawing shows where it sits and how big it is.
2. **Bend it to the body**, so nothing floats and nothing goes inside. Bend the piece as a whole (see "Fit with whole-piece moves" above), never the body.
3. **Make it follow the bones.** Every point of the piece takes the weights of the skin under it. That is the rule for fitted clothing; hanging cloth and rigid plates get their own bones (`rigging.md`).

Then the fixes, each of which the tutorial found by turning it off:

- **Hidden skin:** without it the body comes through the clothes when running. See the rule above.
- **Order of the layers.** Each piece has a place in a fixed order (belt over top, top over trousers), and what lies under a piece is pushed in a little. The push depends on the piece above being worn: their trousers stayed pushed in with the boots off and the legs looked like sticks.
- **Real cloth for everything that hangs.** A hanging panel without it is a stiff board and the knee goes through it (the same defect the first dragon had). The cloth is limited by how far each point may move, and the legs push it away.
- **The stance gives way to the gear.** Hands ended up inside the belt pouches, so the arms are held a little wider; a sword on the hip went through the leg on every step until it moved with the leg. Check the idle and the walk with the outfit on, not on the bare body.

What stayed unsolved for them: one hero's armour does not fit the other body, and capes still fold badly in a low crouch. Budget they give: about 2 dollars of Tripo and 15 minutes per piece.

Two more points from it:

- A whole dressed character from Tripo is "a shell, with no body under the clothes" (they cut one in half). Our whole dragon did have skin under its armour when segmented, so this varies; check before relying on either.
- Studios merge all pieces into one model so the game draws one thing. For two fighters on screen this does not matter; it would for crowds.

## Choosing among Tripo's versions

- Ask for each piece in several polygon counts and export all of them: the best one was a different count for the head and for the body.
- Compare by numbers first (real face count, loose shells, open edges, outline match with the piece's drawing from front and side), then by one close picture of the hard places: hands, face, feet.
- Look for nonsense the numbers miss. One body had a ring through the palm.
- Tripo's pieces are made of loose shells with open edges (113 shells on one head). That is normal; closing them is hidden work.
- Look from above and from the ends too, not only from the sides the pictures showed. The red dragon's four tails all looked right from the side and all had two rows of spikes.

### Rearranging beats regenerating

When every version has the same fault in layout and the parts are loose shells, move the shells instead of asking for more versions. The red dragon's tail (`scripts/tail_fixes.py`): one row of spikes deleted, each spike of the other row turned upright as a whole and set on the top centre line, the body scaled on one axis to a round section. No vertex is moved on its own, so no detail is lost. Take the target sizes from the approved picture by measuring it (spike heights along the tail), not by eye. Do it on the untextured version: the user then uploads the repaired model to Tripo as a `.glb` and textures it there with the same picture, which worked as well as on Tripo's own model.

A part added to a piece (a strap, a cord, a buckle) is drawn in the piece's own upright position, level with something on the piece such as a row of rivets. Use the fit to the body only to know where the body is. The red dragon's shin guard cords were first drawn level on the leaning leg, and came out slanted on the guard, which is how the user sees it in Tripo.

### Giving a flat piece depth and curve

A thin piece made from one flat picture (a wing, a cape, a fin) comes flat as a board, and its sheet is a few hundred big faces. It can be curved without a cut or a redraw, as long as every step moves each vertex by a smooth rule (`wing_fixes.py` of the red dragon is the worked example):

- **Texture it flat first.** The picture is flat, so Tripo's texture fits the flat model exactly. Curve the textured model afterwards; the texture layout follows the vertices.
- **Add faces before bending.** A big face cannot curve. Cut every edge longer than about 1% of the piece until none is left; the texture layout is carried along.
- **Bend by length along the piece, not by pushing points sideways.** Lay the piece on a curve so that distances along it stay the same and thickness stays square to the surface. Then print how much the edge lengths changed: the median must stay at 1.00, and a few percent at the extremes is the thick parts on the inside of the bend.
- **Keep the bend gentle and even.** About 25 degrees along the span, spread almost evenly, and no more than 10 across it. A bend that grows toward the tip makes a hook, and a strong second bend makes the finger tips leave the surface one by one. The skeleton can add more curve in a pose.
- **Sag between the ribs, not on them.** Find the ribs by thickness (rays through the piece on a fine grid), make the sag grow with the distance to the nearest rib, and blur that picture before using it: the rib outline on a grid is stepped, and the steps show as stripes in the sheet.
- Know which face of the piece is the front before choosing the direction. A picture cut from the back view gives a model whose pictured face is the back.

## Proving nothing was lost

Before showing the joined figure:

1. For each piece, compare its points with the delivered file after undoing the whole-piece move. Print how far the points moved outside the hidden areas. With whole-piece moves this is zero; with a lattice it is smooth and small. Any jump is a mistake.
2. Render the same close view of the delivered piece and of the joined figure side by side (face, hands, one clothing border). Give these pairs to the critic, and show them to the user.
3. The joined figure goes into a new file made by script. The delivered files are never changed.
