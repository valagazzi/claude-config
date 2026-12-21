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

**Keep every piece unassembled, for skins.** Characters will have skins, and the first design is only the base skin (user, 21 December 2026). After joining, nothing that went into the character is deleted: each approved piece keeps its picture or pictures, its Tripo delivery exactly as it arrived (FBX and texture, in its own folder), and its place as a separate object in the working file. The joined character is a new file made by script from those pieces, so a skin can swap one piece (other trousers, another head, new gauntlets) and be rebuilt without touching the rest. The rule against keeping failed assets covers rejected tries only, never an approved piece.

**Hide the skin under clothing, per outfit.** Skin under clothing pokes through as soon as the character moves. Keep the whole body in the working file and record, for each clothing piece, which skin it covers (with a margin under the piece's edge); at export, leave out the skin covered by the pieces that outfit wears. A body that is cut once for one outfit cannot wear another.

**Keep the texture layout.** Each piece comes with its own texture. Anything that changes the mesh's faces on a visible area (remesh, decimate, a new unwrap) loses it. Cutting away hidden faces is safe.

**Scale to the master design, not to a piece's own drawing.** The first head was drawn 16% of the height wide where the design had 14%, Tripo followed the drawing, and the head had to be scaled to 88% after the user said it looked too big. Measure each piece's size against the master image before joining.

**Mirror only rigid pieces.** A shoulder plate with one bad side can be made from its good side. Skin and cloth are kept as delivered.

**Match colours by measuring.** If the white of the head and the white of the body differ, measure the mean colour on both sides of the join and shift one texture as a whole. Do not repaint. (Not tested yet.)

## Putting clothes on the body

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

## Proving nothing was lost

Before showing the joined figure:

1. For each piece, compare its points with the delivered file after undoing the whole-piece move. Print how far the points moved outside the hidden areas. With whole-piece moves this is zero; with a lattice it is smooth and small. Any jump is a mistake.
2. Render the same close view of the delivered piece and of the joined figure side by side (face, hands, one clothing border). Give these pairs to the critic, and show them to the user.
3. The joined figure goes into a new file made by script. The delivered files are never changed.
