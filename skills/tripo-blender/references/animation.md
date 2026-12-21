# Animation

Example scripts (dragon): `anim.py` (the system), `41_moves.py` (every move), `poses.py` (test poses and the fist), `28_fist_solver.py` (thumb angles).

The user wants attacks that look painful and reactions that look as if the hit really landed. Animations and how they read are a key part of the game: realistic, very visual, and checked against references.

## Before keying a move

Look for references online and name them in the notes: technique breakdowns of the real move (how a jab, an uppercut, a roundhouse is thrown), fighting game animation write-ups (Capcom's Street Fighter animation column), and talks on hit stop. A move made from memory reads as a stiff pose change.

## How moves are written

- **As controls, not bone angles:** where the hips, feet and wrists are in game metres, how the chest leans and turns, where elbows and knees point. Inverse kinematics solves the limbs. This is what lets the same move play on a body with other proportions.
- **Every attack twice:** once for the nearest opponent and once for the furthest. The game mixes the two by the real distance, so the fist lands on the target wherever the opponent stands.
- **All moves in one clip at 60 frames per second,** with a small text file beside it saying where each move starts, how long it is and whether it loops. The game shows the frame the fight rules are on, so the animation can never drift from the rules.
- **Hand targets scale with the arm.** A body with shorter arms makes the same gesture nearer its shoulder (multiply by its arm length over the length the moves were written for). Where the hand must be at an exact point, such as a punch at contact, the pose says so and the scaling is off for that key.

## Contacts

On the contact frame, print where the fist or foot is and where the opponent's target is (face, chin, belly, shin, measured on the model in its stance), for both the near and the far version. Tune until they agree to about 2 cm. Re-measure the targets for every new body: they moved by 1 to 3 cm between two models of the same character.

Make sure the printed point is the part that hits. A report that compares the ankle bone with a shin target shows a gap that is not there on screen, or hides one that is.

## What makes a hit read

- The contact pose comes first and is the most stretched. Short wind-up, long recovery, and the attacker follows through the target instead of stopping at it.
- The first frame of a hit reaction is already the full blow. The game freezes both fighters on that frame (hit stop), so a reaction that eases in shows someone who has not been hit yet.
- One reaction per kind of hit: the head snaps for a jab, the body lifts for an uppercut, the leg is taken by a low kick, the body folds and falls for a heavy kick.
- In a kick, tilt the hips back instead of raising the thigh past 90 degrees, or the thigh goes into the belt.

## Arms and the chest

- When the chest faces the camera, place the back hand from the back shoulder, not from the hips, or the arm crosses the chest.
- The solver keeps wrist, forearm and elbow outside an egg-shaped volume around the torso. That volume is measured per body. After a model swap an arm went into the chest twice, and the user found it in play after the pictures had passed it. Re-measure it for a new body and re-bake every move.
- "Out of reach" reports from the bake are a list to read, not noise: each is a hand that could not get where the pose wants it.

## Tail, cloth and other followers

These follow the body by springs, frame after frame.
- A tail with longer bones needs a stronger pull, or it folds into sharp Z corners. Also limit how far each tail bone may stray from where the pose points it (35 degrees on the dragon), and rest it on the floor at its own thickness, not at zero height where it sinks in.
- A hanging tail swings sideways by turning about the front-to-back axis. Turning it about the vertical axis does nothing visible.
- Fast moves need more lag and curl in the tail, or it reads as a stick.
- Cloth collides with the legs, so a raised knee pushes a long panel out into a wide sheet. That is the cloth's length, not the weights: prefer short panels in the design.

## Hands

- A fist closes in two stages: first the fingers turn together in the palm's plane, then they fold. The thumb's angles come from a solver, not by eye. A stronger last bend pushes the claws out through the back of the hand.
- Fist code written for one rest pose (palms forward, thumbs up) is wrong for a model with palms down. This is one more reason for the saved rest pose.
- Fused fingers from Tripo cannot make a clean fist: say so, and ask for spread fingers in the next image.

## Held poses and attacks in the air

- **A clip whose last frame the game holds** (a crouch, a falling pose) must run until the followers are at rest, about 40 frames after the last key. Cut short, it freezes the tail in the middle of its whip for as long as the pose is held.
- **A strike that is held** (an attack in the air stays out for all its hit frames) needs a key that pins every control at the end of the hold. Each control moves from its own previous key, so without it the chest and hips start drifting to the next pose the frame after the strike.
- **Aim an attack from the air at the height the rules first let it touch from**, not at an average height. Pressed early it connects the moment the opponent comes into reach, which is the highest point allowed: aimed for a lower jumper, the fist passes over the head on exactly the most common hit.
- **The tail's lift is per bone and adds up.** Sum it along the tail (and add the hips' lean) before choosing a value: 12 degrees a bone on eight bones stands the tail straight up.
- **A low pose is checked by a number too:** print the top of the head in the crouch and compare it with the height the high attacks pass at.

## Checking

- While tuning: print numbers, and render small side strips of a few frames (`41_moves.py` has a strip mode) only when a pose must be seen.
- Feet slide on the way back to the stance: check by script.
- Before calling a move done: look at it in the game engine's pictures, then rebuild the game so the user can play it. Timing cannot be judged from still pictures.
- One move at a time. Show the user a move that is finished rather than six that are half done.
