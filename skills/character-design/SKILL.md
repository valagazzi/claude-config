---
name: character-design
description: Design a character for the user's anime fighting game and write its image prompts - what makes a character appealing, the simple anime look, and the rule that every character is designed and generated in separate pieces (head, body, tail, each piece of clothing) that Claude then joins in Blender without losing their detail. Use whenever the user wants a new character, a redesign, a concept or image prompt, an outfit or skin, asks whether a design is good enough, or sends a concept or piece image to check - even when Tripo and Blender are not mentioned yet.
---

# Character design

The user's rules for every character of the game, given on 20 December 2026 after two dragons were built (one from pieces, one as a whole Tripo model). This skill covers the design and the images. What happens after the images (Tripo settings, joining the pieces, rig, animation, export) is in the `tripo-blender` skill.

## The three rules

**1. Every character is designed in pieces.** Head, body, tail and each piece of clothing get their own image and their own 3D model. Claude joins them in Blender. A whole dressed character generated in one go fused the clothes to the body and blurred the small things; separate pieces also make skins and outfit changes possible later. Skins are planned: a character's first design is its base skin, so every approved piece (pictures and 3D model) is kept as it is after the character is joined.

**2. Characters must be appealing.** The player should want to pick this character, look at it and learn who it is: an interesting design with a clear personality. This is not about sex appeal. It is the main selling point of the game, so the design gets real effort before any 3D is made.

**3. Simple anime, sometimes cartoonish, never complex.** A design that the tools can build cleanly beats a rich one that arrives smeared. Simple is about the outfit and the surface (few pieces, flat colours, no fine texture), not about the body: muscles are drawn. An earlier version of this rule asked for muscles "suggested by the silhouette"; the first image came out looking like a child, and the user removed it (21 December 2026). Detail that the generator cannot hold is left out now; the graphics can be redone when the tools improve.

Rule 3 serves rules 1 and 2: simple pieces join without visible seams, and a clean simple design reads as more attractive than a detailed one with defects.

## Designing for appeal

Decide these in writing before the first prompt, and show them to the user in a few lines, not as a long document.

- **One sentence of personality.** Who is this, and what attitude do they show standing still? ("A young dragon prince who has never lost and knows it.") Every later choice is checked against this sentence. A design with no sentence comes out generic.
- **A silhouette you could recognise filled in black.** Players read the outline first, and in a fighting game the body is always moving. Give the character one or two shapes nobody else in the roster has (horns, a mane, a tail, a huge sleeve), and keep hands and feet large so strikes read.
- **A shape language that matches the personality.** Round shapes read as friendly, square as solid and strong, triangles as fast or dangerous. Pick one as the main shape and repeat it in head, body and outfit.
- **Three colours and one accent.** One main colour for most of the figure, one second colour, one small accent that pulls the eye to the face or the fists. More colours come out muddy in the texture and weaken the read at game distance.
- **The face carries the charm.** Large clear eyes, readable brows, one expression that fits the sentence. Spend the detail budget here; keep the rest plain.
- **One signature detail, not ten.** A single memorable thing (a broken horn, a gold ring on the tail) is remembered. Ten small ornaments are noise and arrive smeared.
- **Contrast of big and small.** Big plain areas next to one small area of detail. Even detail everywhere reads as texture, not as design.
- **An age, said in words.** The user wants adults unless they say otherwise. Write the age and the proportions into the prompt ("adult, about thirty, about eight heads tall, small head for the body, narrow eyes"). "Young", big eyes, a short muzzle, a large head and smooth undrawn muscles together gave a child.
- **Its own look.** Before sending a prompt, ask which famous character the list of features adds up to, and change the ones that do. Spiky flame-shaped hair, a waist sash, loose martial arts trousers, wristbands and a bare chest in "simple clean anime, slightly cartoonish" came back looking like a Dragon Ball character. Do not name the series in the prompt (that pulls towards it); change the features and ask for "his own look, not resembling any existing character".

When the user sends an image, judge it against this list and say plainly what weakens it. For a design that matters, start one fresh critic agent with the image and the question "would a player pick this character, and what makes it look amateur or generic?" At most two rounds.

## The simple look

- Flat colour areas with one clear painted shadow tone per material. No fine scales, leather grain, engravings, thin straps, buckles or thin trims.
- Anatomy drawn: clearly defined muscles (chest, abdominals, shoulders, arms, legs) in clean lines and two shadow tones. No veins, tendons or skin texture.
- Adult proportions: about eight heads tall, clear taper from shoulders to waist, hands and feet a little large so strikes read. A larger head reads as a child.
- Clothing as few, large, fitted pieces, each with one thick border at most. Long skirts, loose sleeves and hanging cloth panels caused most of the defects in the first dragon (they cut through the legs in kicks); use them only when the character is nothing without them, and then as one piece that can get its own bones.

## The pieces

| Piece | Always? | Notes |
|---|---|---|
| Head with neck | Yes | Mouth slightly open with teeth showing, so the jaw can be animated. Short hair, horns, ears and crests stay on the head |
| Hair or mane | Only if long or swinging | Otherwise part of the head |
| Body, undressed, no head | Yes | A plain figure like an action-figure base. Hands open, fingers clearly separated and spread: fused fingers cannot be repaired later |
| Tail, wings | If the design has them | Drawn straight and on their own. A tail generated with the body came out curled around the legs |
| Each piece of clothing | Yes | Drawn alone, as if worn by an invisible body in the same pose as the body piece |
| Weapon, large accessory | If the design has it | |

**Design a cover for every join.** Where two pieces meet there will be a seam, and hiding it by sculpting is how detail gets destroyed. So the design itself puts something over each join: a collar, ring or scarf over head and body; a belt or sash over the top of the trousers; a ring or the waistband over the base of the tail; cuffs where a glove ends. Check this before the user generates anything: a join with no cover means a change to the design, not a promise to fix it in Blender.

Very simple hard shapes (plain rings, bands, cuffs) can be modelled by Claude in Blender instead of generated: they come out crisper and cost the user nothing. Offer it; the user decides.

## The route

1. **Personality and design choices**, a few lines (see "Designing for appeal").
2. **Master design image.** One prompt, written from scratch unless the user gives a reference: the whole character, dressed, front view. It is the design to approve, and the source every piece is taken from. It does not go to Tripo.
3. **The user approves the master**, or asks for changes. Do not write piece prompts for a design that is not approved.
4. **Side and back of the dressed master.** Two edits of the approved master. Together with the front they show where every piece sits and how big it is, which is what Claude places the 3D pieces from; they also settle the back of the design.
5. **Piece images.** One edit prompt per piece, each attaching only the master image, so all pieces share its proportions and colours. Pieces written as fresh text prompts do not match each other.
6. **Check the piece images** before any 3D: the list below. Tell the user exactly what to regenerate.
7. **Views and Tripo, one piece at a time**: `tripo-blender`, `references/concept-and-tripo.md`.
8. **Joining**: `tripo-blender`, `references/assembly.md`.

Keep the prompts of a character in a file in its project folder, not only in the chat: the chat was lost once.

## Writing the prompts

The user wants prompts in English, ready to paste. Under each prompt, one line naming the choices that are Claude's own, so they can be undone.

Master design:

```
Character design for a 2.5D anime fighting game: <who it is, one line with the age and the personality>. Full body, everything in the frame.

Character: <age and proportions>, <head and face with the expression>, <build with clearly defined muscles>, <hands and feet>, <tail or other features>.

Outfit, minimal, <the three colours and the accent>: <each piece in one short sentence>. No straps, no buckles, no thin trims, no engravings, no small ornaments.

Style: modern anime fighting game character art with a mature, sharp look: adult proportions, clean confident line work, flat colours with cel shading in two shadow tones, clear readable shapes with no fine texture. His own look, not resembling any existing anime, manga or game character. Even neutral lighting, no cast shadow on the ground, plain light grey background, no text, one figure only.
```

What the image generator took literally in the dragon's first images (21 December 2026):

- A comparison is drawn, not understood: "markings like the stripes of a tiger" gave a tiger. Describe markings by count, length and where each one runs.
- A black band of marking around the neck came back as a collar. A join on bare skin gets no band; join plain colour to plain colour.
- Slit pupils, a grin full of sharp teeth and heavy brows gave a villain. For a likeable character ask for round pupils, relaxed brows and a closed smile, and say "not a villain".
- Knee plates over trousers read as modern knee pads, not as medieval armour.
- The friendly face overshot: "a hero the crowd cheers for", open eyes and a warm smile gave a child or a very good guy. For a confident adult ask for a neutral face: medium eyes slightly narrowed, a level brow that is not frowning, a faint smirk, and "neither a villain nor cute".
- "A chain wound around the forearm" was drawn over a gauntlet that reached the elbow. Say where each piece of armour ends, that the skin next to it is bare, and that skin shows between the turns.
- A new angle of a creature falls back to the creature's usual anatomy: the side view of the humanoid dragon's head came on a long curved dragon neck with a row of spines, twice, although the prompt said "short thick neck, as on the character". Describe the shape itself ("a short straight vertical column like a bodybuilder's neck, shorter than half the head, the head does not lean forward"), say "a humanoid who stands upright like a man", and list the only spikes the piece may have.
- When the tool keeps getting wrong a part that will be cut away or hidden anyway, stop prompting and trim the picture. Four tries could not give the head's side view a humanoid neck; the head piece only needs a short stub under the jaw, because the body piece brings the neck, so both head pictures were whitened below the same row with a small script. Ask first which part of a piece the 3D model really needs.
- The user wants the draconic detail on the head (scales, spines, frills): do not ask the tool to strip detail from a picture the user likes in order to match a plainer view.
- A bare chest gets nipples unless the prompt says "no nipples". Do not write "smooth chest" or "the belly stays plain white": that erased the abdominal muscles. When asking for something to go, name what stays drawn.
- Rings of constant width around arms, legs and tail read as stripes or tape, and three on a tail was too many for the user. Markings that taper to a point at both ends read as skin; at most one kind of ring.
- Once an image is close, change it with an edit (the image attached, "keep everything else exactly as it is") before regenerating from text, which rolls every good part again. One change per edit, each from the last good image: four changes in one edit lost the muscles and, in one result, the gauntlets, and left the face as it was.

The master carries no pose and no angles: the user lets Tripo make those (21 December 2026). The piece images still say their pose, because body and clothes must match.

Piece (an edit of the master, with only the master attached):

```
From the attached character design, draw only <the piece>, in exactly the same design, colours and style. <What it must show: pose, what is open or spread, where it is cut off>. Remove everything else: <the list>. Front view, straight on, the <piece> large and centred, even neutral lighting, plain light grey background, no text.
```

For clothing add: "shown empty, as if worn by an invisible body, keeping its worn shape". For a part taken from the body (head, tail) say where it stops, as "stops at a straight line", and add "do not draw the inside: no cross-section". The words "clean flat cut" were drawn as a slice of meat. Word a piece as an edit that keeps what is drawn ("keep the head exactly as it is drawn, erase everything else, then show it larger"), name the view ("straight from the front at eye level, face looking at the viewer"), and describe the body part as it is on this character ("short thick neck, as on the character"): asked to "draw only the head and the whole neck" with several views attached, the tool drew a new head in three-quarter view on a long dragon neck. Attach one view for a front picture. Tool (user, 21 December 2026): for these piece edits Grok followed the keep-and-erase prompt, while Nano Banana returned the whole character with the same prompt.

## Checking an image before it goes to 3D

- The piece is alone: nothing else from the character is left in the picture, nothing is cut off by the frame.
- It matches the master: same colours, same proportions, same number of horns, fingers and toes.
- Nothing touches anything else: arms clear of the body, fingers apart, legs apart.
- Large in the frame, plain grey background, even light, no text.
- Simple enough: any thin or tiny thing that survived is asked out.
- Body and clothing pieces stand in the same pose, so the clothes will fit.
- Every join has its cover in the design.
- Pieces of one material have one tone. Measure it, do not judge by eye: the median grey of the red dragon's shin guard was 0.31 against 0.19 for its gauntlet, from the same concept. A gamma curve on the picture fixes it without moving white or the outlines.
- Front and back of one piece have the same outline and height. A back made on its own does not match (the shin guard's back came as a flat-topped tube without the front's knee point), so it is drawn from the approved front.
- A glove, boot or sleeve is drawn for the body it goes on. The red dragon's glove came with fingers closed like a fist while the body has open hands: the fingers would come through closed iron.
- The pictures of a piece show every side that will be seen. The dragon's first gauntlet was cut from a view with the arm at his side, so only the back of the hand was drawn, and then asked for without fingers: Tripo left the palm open and his hand showed through it. A glove gets a palm picture and a knuckle picture, hand open and flat, and is a complete glove with its own fingers; the body's hand under it is hidden.
- Armour that wraps a limb is drawn on the real body, not on the master. Once the body model exists, render that limb (front, side, back) and have the piece drawn over the render: the master's shins were longer and thinner than the Tripo body's, and the greave drawn from the master could not be worn (its hollow 0.16 to 0.31 of its height, his leg 0.24 to 0.40).
- The picture is as sharp as the others. A piece cut out of the concept by hand is small and blurry, and carries bits of what was next to it; it is redrawn from the cut.

## Writing down what is learned

When the user corrects a design, or a design choice turns out to help or hurt in 3D, add it here as one item with its reason, in the section it belongs to, and rewrite any older item it replaces. Facts about one character (its colours, its personality line, its prompts) stay in that character's project notes. Tell the user in one line that the skill changed; commit the config repo only when they ask.
