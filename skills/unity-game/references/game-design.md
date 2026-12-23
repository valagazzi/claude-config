# Game design

The numbers here are the fighting game's. For another game, take the way of deciding, not the values.

## How to design with the user

- Start from what they want to feel. For the fighting game: "a lot of emphasis on when the attacks land, and the reactions of the giver and receiver; attacks should look painful".
- Agree on the smallest version that shows that feeling (four attacks, one character, one stage) and build it end to end before widening it.
- Write the rules as a table in `docs/design.md` and assert the same table in a test, so the document cannot drift from the code.
- Give each option a role and a weakness. If two moves do the same job, one of them is not needed yet.
- Decide by playing. Pictures prove poses and tests prove hits; only the user playing can judge timing and feel. Rebuild the player whenever there is something new to feel.

## The fighting game's rules

- 60 steps per second, 1000 health.
- Four attacks, each with startup, active and recovery frames, damage, chip damage on block, reach, stun on hit and on block:
  - Light punch: fast and safe.
  - Low kick: long, but loses to a jump.
  - Heavy punch: the answer to a jump.
  - Heavy kick: knocks down, and is punishable when blocked (-11).
- Blocking only on the ground and only by holding block. Walking back does not block.
- Attacks land high, mid, low or from above. A standing block stops all but low; a crouching block stops all but attacks from above; high attacks pass over a crouching fighter. Each button gives one attack standing, one crouching and one in the air, each with its own job (uppercut: strongest answer to a jump, very punishable; sweep: the low knockdown; jump kick: far and knocks down; jump punch: weak, but landed late it leaves time for a follow-up).
- A fighter held in a block must still be able to switch between standing and crouching. Otherwise a blocked jump attack followed by a low attack cannot be blocked at all.
- An attack from the air must not reach a crouching fighter on the way up: give the crouch a lower target and check it with a test, or a jump from close range is an attack from above that nobody can react to.
- When a rule adds a correction for one case (a lower target for attacks from the air), write the test for the plain case too: the first version made every ground attack miss a crouching fighter.
- A press up to 6 frames early is remembered, so inputs do not feel dropped.
- A hit in the air always knocks down. A knockdown lasts 70 frames and cannot be hit.
- Bodies keep 1.0 m between their middles. At 0.8 m two fighters read as a clinch. When that distance changed, every reach changed by the same amount so all margins stayed.

## What makes a hit feel like a hit

All of these together; removing any one makes hits feel soft.
- **Hit stop:** both fighters freeze for 8 to 14 frames by weight.
- **Nothing but the camera moves during the freeze.** The two fighters hold the exact picture of the blow. A tremble of the receiver (5 cm, alternating) pulled the jaw off the fist every other frame, and a white flash hid his face on the frames that matter: both were removed once the blows landed to the millimetre. The user wants hits that look real and damaging, with no cartoon effects.
- **The first frame of the reaction is the full blow,** because the freeze holds on it.
- **A reaction per blow,** not per strength: head snapped back by the jab, thrown up by the heavy punch, driven down by a punch from the air, the lead leg taken by the low kick; and a different fall for each blow that throws (kicked in the belly, lifted by the chin, swept, kicked out of the air, hit while jumping), plus a crumple when a light blow ends the round. The face is part of each one: pain on the blow, the eyes shut and the jaw loose when he is out.
- **Camera shake** by weight, with a setting to turn it off.
- **No burst drawn on the hit.** A spark at the point of contact was tried, small and large, and the user asked to take it out: it read as an explosion over the characters. With good animation, the freeze, the camera shake and the sound carry the hit. Add one only if asked.
- **Sound:** a swing three frames before the attack becomes active, a hit sound per kind, a hurt layer on heavy hits, a thud on the frame the body lands. Generated placeholder sounds are fine for a proof of concept.
- **The attacker** has a short wind-up, follows through the target and recovers slowly.
- **The fist lands on the target,** on the surface and not near it: each attack is animated for the nearest and the furthest opponent and mixed by the real distance, with the corrections measured in the animation step (the `tripo-blender` skill, `references/animation.md`, "Landing a blow exactly" and "Blows the rules stop or delay").
- **The thud of a fall comes on the frame that fall's back meets the floor,** which differs per knockdown: record it per fall when the hit lands, not as one constant.
- **Reach numbers are part of the picture.** A reach the limb cannot honestly make is a hit drawn as a miss. When an attack's reach was cut to what the kick reaches (and said so to whoever owns the rules), the blow could land.

## Menus and settings

- One settings panel, shared by the main menu and the in-game menu.
- Each option applies at once and is saved.
- A quality preset sets several options at once and stops showing as chosen once they are changed one by one.
- Visual settings players expect: anti-aliasing (offered as edge smoothing), render scale, camera shake on or off, an fps counter.
- Sound settings: an effects volume at least.
- Controls: rebinding, where taking a used key swaps the two.
- Practice games are not written to the player's record.
- The character screen builds one card per roster entry, and shows the chosen character standing at ease, facing the camera.

## Art direction decisions that affected design

- Characters are generated whole in Tripo and rigged by script (see the `tripo-blender` skill). Designs with few, large clothing pieces survive that route; thin straps and small ornaments do not.
- With the cel shader, ask for the texture with the shading painted in.
- The user compares options in the game itself. When two versions are in doubt, put both in as selectable entries, let them look, and remove the loser the same day.
