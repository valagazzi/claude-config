---
name: character-design
description: Design a character for the user's anime fighting game and write its image prompts - what makes a character appealing, the simple anime look, and the rule that every character is designed and generated in separate pieces (head, body, tail, each piece of clothing) that Claude then joins in Blender without losing their detail. Use whenever the user wants a new character, a redesign, a concept or image prompt, an outfit or skin, asks whether a design is good enough, or sends a concept or piece image to check - even when Tripo and Blender are not mentioned yet.
---

# Character design

The user's rules for every character of the game, given on 20 December 2026 after two dragons were built (one from pieces, one as a whole Tripo model). This skill covers the design and the images. What happens after the images (Tripo settings, joining the pieces, rig, animation, export) is in the `tripo-blender` skill.

## The three rules

**1. Every character is designed in pieces.** Head, body, tail and each piece of clothing get their own image and their own 3D model. Claude joins them in Blender. A whole dressed character generated in one go fused the clothes to the body and blurred the small things; separate pieces also make skins and outfit changes possible later.

**2. Characters must be appealing.** The player should want to pick this character, look at it and learn who it is: an interesting design with a clear personality. This is not about sex appeal. It is the main selling point of the game, so the design gets real effort before any 3D is made.

**3. Simple anime, sometimes cartoonish, never complex.** A design that the tools can build cleanly beats a rich one that arrives smeared. Say "strong" with the silhouette (wide shoulders, big forearms, narrow waist), not with twelve drawn muscles. Detail that the generator cannot hold is left out now; the graphics can be redone when the tools improve.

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

When the user sends an image, judge it against this list and say plainly what weakens it. For a design that matters, start one fresh critic agent with the image and the question "would a player pick this character, and what makes it look amateur or generic?" At most two rounds.

## The simple look

- Flat colour areas with one clear painted shadow tone per material. No fine scales, leather grain, engravings, thin straps, buckles or thin trims.
- Anatomy as large simple forms: chest, shoulders, forearms and calves as clear volumes, with at most a few soft shadow shapes. No drawn abdominals, veins or tendons.
- Proportions pushed a little: larger head, hands and feet than a real body, clear taper from shoulders to waist.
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
Character design for a 2.5D anime fighting game: <who it is, one line with the personality>. Full body, front view.

Character: <head and face with the expression>, <body as simple forms>, <hands and feet>, <tail or other features>.

Outfit, minimal, <the three colours and the accent>: <each piece in one short sentence>. No straps, no buckles, no thin trims, no engravings, no small ornaments.

Pose: standing straight and symmetrical, arms held away from the body, hands open with five clearly separated fingers spread, feet shoulder-width apart, looking at the viewer.

Style: simple clean anime, slightly cartoonish, bold readable shapes, large flat colour areas with one soft cel shadow tone, muscles suggested by the silhouette and not drawn in detail, even neutral lighting, no cast shadow on the ground, plain light grey background, no text, one figure only.
```

Piece (an edit of the master, with only the master attached):

```
From the attached character design, draw only <the piece>, in exactly the same design, colours and style. <What it must show: pose, what is open or spread, where it is cut off>. Remove everything else: <the list>. Front view, straight on, the <piece> large and centred, even neutral lighting, plain light grey background, no text.
```

For clothing add: "shown empty, as if worn by an invisible body, keeping its worn shape". For a part cut from the body (head, tail) say where it ends and that the cut is a clean flat end.

## Checking an image before it goes to 3D

- The piece is alone: nothing else from the character is left in the picture, nothing is cut off by the frame.
- It matches the master: same colours, same proportions, same number of horns, fingers and toes.
- Nothing touches anything else: arms clear of the body, fingers apart, legs apart.
- Large in the frame, plain grey background, even light, no text.
- Simple enough: any thin or tiny thing that survived is asked out.
- Body and clothing pieces stand in the same pose, so the clothes will fit.
- Every join has its cover in the design.

## Writing down what is learned

When the user corrects a design, or a design choice turns out to help or hurt in 3D, add it here as one item with its reason, in the section it belongs to, and rewrite any older item it replaces. Facts about one character (its colours, its personality line, its prompts) stay in that character's project notes. Tell the user in one line that the skill changed; commit the config repo only when they ask.
