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
- A press up to 6 frames early is remembered, so inputs do not feel dropped.
- A hit in the air always knocks down. A knockdown lasts 70 frames and cannot be hit.
- Bodies keep 1.0 m between their middles. At 0.8 m two fighters read as a clinch. When that distance changed, every reach changed by the same amount so all margins stayed.

## What makes a hit feel like a hit

All of these together; removing any one makes hits feel soft.
- **Hit stop:** both fighters freeze for 8 to 14 frames by weight.
- **The receiver** trembles during the freeze (a small offset that alternates and fades) and flashes white for about 0.06 s.
- **The first frame of the reaction is the full blow,** because the freeze holds on it.
- **A reaction per kind of hit:** head snap, body lifted, leg taken, folded and knocked down.
- **Camera shake** by weight, with a setting to turn it off.
- **A spark** at the place on the body that was hit. Keep it small: a large burst hid the faces on heavy hits.
- **Sound:** a swing three frames before the attack becomes active, a hit sound per kind, a hurt layer on heavy hits, a thud on the frame the body lands. Generated placeholder sounds are fine for a proof of concept.
- **The attacker** has a short wind-up, follows through the target and recovers slowly.
- **The fist lands on the target:** each attack is animated for the nearest and the furthest opponent and mixed by the real distance.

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
