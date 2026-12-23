# Animation

Example scripts (dragon, `fighting_rpg/Art/Dragon/scripts`): `figure.py` (poses him from numbers without Blender), `motion.py` (clips), `follow.py` (tail, wings, cloth), `moves.py` (every move), `probe.py` and `touch.py` (a move in numbers before baking), `aim.py` (blows that land at every distance), `tables.py` (numbers for the game), `motion_check.py` (cuts counted on baked clips), `strip_render.py` (pictures). The direction of every move is `5_animation/brief.md`.

The user wants attacks that look painful and reactions that look as if the hit really landed. Animations and how they read are a key part of the game: realistic, very visual, and checked against references.

## Before keying a move

The user's verdict on the dragon's first 49 moves (23 December 2026): a day and a half of posing by numbers with reviewer loops gave moves that were "not bad" but poses (block, crouch) that "look just off", and "this approach clearly is not worth it". So, before any move is keyed:

- Ask for the reference of each key pose (stance, crouch, both blocks, jump, each attack at contact, hit reactions, knockdown), seen from the game's camera: a screenshot, a drawing, or a generated picture of this character in that pose. Match joint angles to it; do not invent a pose from a description.
- Better still, start from motion capture: the user downloads clips of the moves (FBX on a standard humanoid skeleton), they are retargeted to the character, and the work here is contacts, timing and the followers (tail, wings, cloth).
- Show one sheet of the key poses to the user before animating anything between them. They see "off" at a glance; pictures judged here do not.
- What made the dragon's low and guarding poses look off, against photographs of boxers and wrestlers: **a crouch folds at the hips, not in the back** (pelvis tipped forward 30 degrees, spine bent only 16, hips sat back over the rear heel, head up; pelvis upright with 50 degrees in the spine is a kneeling man), and **a guard hangs from the elbows** (elbows down over the ribs, forearms upright, fists at the brow just in front of the muzzle, shoulders turned squarer to the opponent than in the stance; otherwise the near arm has to lie across the face). Wings or a cape on a bent trunk are leant back by about as much as the trunk leans.
- Render held poses alone, side and front, in one sheet in under half a minute, and settle them before solving any move that starts from them.
- Count the mesh cuts of every new held pose before solving the moves that start from it. A guard can read perfectly in the picture with the near fist inside the jaw: the arm hides it, the count does not.
- Agree a time budget per batch of moves and stop at it with what is open written down. No open-ended reviewer loop.


Look for references online and name them in the notes: technique breakdowns of the real move (how a jab, an uppercut, a roundhouse is thrown), fighting game animation write-ups (Capcom's Street Fighter animation column), and talks on hit stop. A move made from memory reads as a stiff pose change.

## How moves are written

- **As controls, not bone angles:** where the hips, feet and wrists are in game metres, how the chest leans and turns, where elbows and knees point. Inverse kinematics solves the limbs. This is what lets the same move play on a body with other proportions.
- **Every attack twice:** once for the nearest opponent and once for the furthest. The game mixes the two by the real distance. Mixing alone does not land the blow in between: see "Landing a blow exactly" below.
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
- **In a side-view fighter a blow must end on the victim's outline as the camera sees it.** A roundhouse that lands its shin on the camera-side ribs is correct in 3D and reads as a leg passing through the body, because the foot lies across him in the picture. Blows that travel along the line between the fighters (a thrust kick with the sole, a straight punch) stop on the outline and read as landing. Three independent reviewers called the roundhouse a blocker; the thrust kick aimed at the same belly passed.
- **The attacker's own limb must not hide his head.** An overhand with the camera-side arm raised the shoulder over his face and read as a hammer; a straight thrown under his own chin keeps the head in the picture. When his back turns to the camera, a wing (cape, shield) folded on the back is seen on edge as a blade or a slab: see the wing rule below.
- **A struck head goes where the camera still sees the face:** back and up (muzzle thrown up), then down turned toward the camera. A head knocked down and away shows only its crown for the whole reaction, and an open jaw on a bowed head sinks into the neck.
- **The frozen picture carries the whole reaction, but the struck part stays where it was.** The first pose of a reaction is on screen for 8 to 14 frames: put the head angle, the flung arms and the face in it, not the first instant of a flinch. Keep the struck landmark within a few centimetres of where it stood in the stance, though: the first try threw the hips and the chest back in that pose, the marks moved 14 to 29 cm and no fist could reach them at the far distance (10 to 17 cm short after solving). The throw back belongs to the frames after the freeze. When a mark does move, move the attack's designed hips and steps by hand first: the solver's knobs only refine.
- **Pitch a struck head in profile.** A head turned toward the camera and pitched back is foreshortened and reads as level; the same pitch in profile reads at once. Aim a straight at the front of the jaw, not at its camera side, or the attacker's glove sits between the camera and the face.
- **A low kick lands below the hem.** Aimed at the thigh it ended inside the victim's cloth and hip plate and read as lost in the costume; aimed at the inner calf, with the struck knee buckled forward in the picture plane, the shin is seen to land.
- **A wing fixed to the chest turns with it: measure what the camera sees before keying it.** When the attacker's back turns to the camera, the camera-side wing points at the camera and is seen on edge, a blade through his own back and hips (a blocker for three reviewers). Two rounds of keys did nothing because they were guesses: `sweep` was already at its limit in the folded stance (fold and sweep share one range), and opening the wing to his side made it worse. A probe that poses the wing and prints how much of it faces the camera (the wing plane's normal against the camera axis) and how many of its points lie over his own head and trunk in the picture found the control that works in minutes: curling the fingers backward and lifting them turned the web toward the camera (0.38 to 0.56 of broadside) and took it off his trunk (32 % of the wing over it, then 10 %); pitching the wing back made it broad but leant its wrist over his face. Write such a probe before the second try, not after the third.
- **Struck arms say something: check what.** Flung arms sell a blow, but three first tries read as something else at game size: both arms thrown up hid the face; two straight parallel arms read as a sleepwalker; a fist overhead read as a cheer and a straight arm forward as a punch. What read as struck: elbows bent, the two arms at different heights and depths, shoulders shrugged, hands open (a fist reads as intent). Render the frozen picture alone at game size and name what the silhouette says before going on.
- **Re-posing a struck picture moves the target: measure the blow against it again.** The game freezes the attacker on the frame his limb meets the victim's new first pose. After the crouching victim's struck pictures were re-posed, the stop tables showed the sole 3.5 cm and the fist 6 cm short of the head at the attack's full reach: a blow frozen on air. Moving the picture's hips those centimetres toward the blow and measuring only those attacks again took ten minutes; found in a recording it would have been a blocker.
- **A blow on its mark can still be out of sight.** A thrust kick landed 0 mm from the belly centre and a reviewer called it a miss: the victim's hips were turned so that his own flank, hip plate and arm stood between the camera and the sole. On the frame the fight freezes on, turn the struck part toward the camera (past the stance if needed) and move the camera-side arm away; then aim again.
- **A stop distance does not say which part is met.** A blow stopped "1 cm from his head" on a crouching victim read as a miss: the fist met his brow from the front, not his chin from below. For a struck picture, place the part that should be hit on the limb's measured path (print the limb's position on the stop frame, then set the victim's hips so that his landmark is there), instead of sliding the victim until some part touches.
- **One struck face per kind of blow.** Head back, eyes shut, mouth open for a jab, a straight and an uppercut made all three read as the same hit. Grade them: a wince with shut teeth and one eye for a light blow; a jaw shoved sideways with the eyes screwed shut for a heavy one; teeth cracked together and eyes started wide for a blow from below; a torn-open mouth with shut eyes for the belly. The same goes for the attackers: one shout for every heavy blow is a mask.
- **Size a reaction in the game's pixels, not in centimetres.** A guard's recoil of 9 cm and 12 degrees looked large in a close render and was 13 pixels in the game's picture, where a fighter is 330 pixels tall: three reviewers called the blocker frozen. Work out pixels per centimetre for the game camera first; a reaction under 20 to 25 pixels of travel, or 15 to 20 degrees of lean, reads as none.
- **A change of face must change the picture.** A jaw that closed from 16 to 7 degrees while staying crooked was "one open mouth for twenty frames" to a reviewer. Move between states that differ in outline from the game camera (mouth open, teeth shut and bared, a gasp, set again), not between amounts of one state. An open mouth under a head thrown back shows a black hole unless the tongue is raised into it.
- **Hold the head up over a folded trunk.** Head bend is relative to the chest: 20 degrees of chin tuck on a trunk folded 50 degrees buries a long muzzle in the chest and three reviewers saw "the head pushed into the torso". On thrown-back and folded poses give the head a bend against the fold, so the face stays in profile.
- **Faces need open eyes at game size.** A lowered brow over a narrowed eye reads as sleepy from the fight camera; a wide eye with an angry brow and bared teeth reads as effort. The same for a victim: a winded gasp with the eyes wide reads, shut eyes do not.
- **The shout peaks one frame before contact,** so the frozen picture has it; a mouth that opens on the contact key is still shut in the hit stop. Give each blow its own face (a hiss for the jab, a grunt with the eyes on the leg for a low kick, a roar for the heavy ones).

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

## Cloth that never cuts through

Cloth solved frame by frame (chains of bones pushed out of colliders) looked done on the stance and three attacks. Counted over all 49 moves, three were clean. What it took:

- **Count before calling it done:** every move, every third frame, face pairs that cross in sight, against the count at rest. Sort the result by pair of parts (cloth and thigh, belt and thigh, cloth and shin), not by move: each pair has one cause.
- **Every part the cloth can meet needs a collider,** not only the thighs: shins, feet and toes (a crouch folds the rear foot up into the hem), forearms and hands (a sweep plants a hand beside the hip plate), belly and chest (a deep fold presses the front panel into the belly). Measure each collider's radius on the posed skin, not on the rest pose.
- **Two side rules.** Cloth hangs on the thighs, so there it keeps the side it has at rest, turned with the thigh. A limb it does not hang on (shin, foot, arm) pushes it straight away from its own middle line, and only as far as the gap they have at rest. Given the thigh's rule, the shin pushed the hem toward the knee and through the foot.
- **Lead the first frame in.** A clip that starts folded (a crouch, a hit reaction) is solved from standing: a dozen in-between poses from rest to the first frame, each settled. Dropped straight into the fold, the cloth starts on the wrong side of a leg and stays there.
- **Leave alone what the belt holds.** Vertices held mostly by the belt cannot leave the hip crease; asked out of it, the first bones of each chain turned upright and stood as spikes in the lap.
- **Skin under a rigid belt follows the pelvis alone.** The thigh's share of the skin reached up under the belt, so every step pushed skin through the belt and the cloth sewn under it. Cut the hip zone's shares off along the belt's lower edge (it is lower in front than behind: measure it).
- **A contact line that is there by design** (a slit in the cloth that lies on the tail's root) is counted at rest and taken off every frame's count, or it hides the real cuts.
- **Skin against skin at a joint is a fold, not a cut:** a raised arm against the shoulder, thigh against shin behind the knee. Find what carries the crossing faces before fixing a pose.
- **Look before fixing a count that lasts one frame.** A wing's fingers sweeping along the floor under a forearm for one frame of a landing counted 148 face pairs and cannot be seen.
- **Count each change alone, then together.** A curled tail stood in a wing in a jump kick: 186 pairs. The tail lowered alone: 170. The half-open wings lifted alone: 114. Both: 0. Judged on the first try alone, the tail change would have been thrown away. And read the other lines of the check after each try (the floor, the neighbouring parts), not only the pair being fixed: the lower tail hung 0.66 m under the clip's floor, which had to be shown harmless (that clip is only drawn alone when he is a metre up).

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

- While tuning: print numbers (`probe.py`), and render small side strips of a few frames (`strip_render.py`) only when a pose must be seen.
- Feet slide on the way back to the stance: check by script.
- Before calling a move done: look at it in the game engine's pictures, then rebuild the game so the user can play it. Timing cannot be judged from still pictures.
- One move at a time. Show the user a move that is finished rather than six that are half done.

## Work dry first

Baking a clip (solving every frame, then tail, wings and cloth frame after frame) takes minutes; a full set took 40. So:

- **Build a posing library that runs without Blender** (plain Python with numpy): a pose in numbers becomes bone channels, the bones' places, and the skinned points of any piece. Every other tool is built on it and answers in seconds. Blender is needed only to write the action and the FBX.
- **Probe a move before baking it:** per key frame print hips, ankles, knees, fists, elbows, snout; how far each foot slides; how near each hand comes to the rest of him.
- **The probe cannot see what follows:** wings lag, plates swing, cloth settles. Where two parts must not touch, leave 4 to 5 cm in the probe. A clearance of 1 cm became a cut in every bake.
- **Count cuts on the baked clip, and only those in sight:** face pairs of two pieces that cross, seen from the game's camera, against the same count at rest. Counts out of sight send you fixing what nobody sees. For a clip the menu shows from the front, count from the front too.
- **A long solve gets a cache** keyed by what it depends on (which controls it may change, the residuals it started from), so a change that does not move the striking limb costs nothing.

## Landing a blow exactly

- **Aim at the struck surface as it is on frame 1 of the reaction,** measured on that reaction, never typed. The game freezes on exactly that pair of frames.
- **Frame 1 of the reaction decides whether the blow can be drawn at all.** The victim's guard hands must be knocked clear of the blow's path on frame 1, and the struck part must be where a body driven by that blow would be. Design the two frames together, then the rest of both clips.
- **Measure the surface before aiming a flat striker.** A sole on a chest needs the chest's slope and the foot's turn, or it lands on an edge.
- **Mixed clips do not land on mixed targets.** Rotations mix along arcs, so half way between the near and the far clip the fist is centimetres off. Solve small changes of the two contact poses so that the striker is on its mark near, far and half way (a joint solve, `aim.py`).
- **An attack in the air is four clips:** near and far, each from as high as the rules let it hit and from just over the floor. Solve the four jointly at the highest and lowest rows only. What the mix is still off at heights in between (3 to 6 cm on the dragon) goes into a small table (5 by 5, distance by height) of how far to move the whole model; the game applies it. Aim that shift at the designed mark, not at the nearest surface.
- **In the hold of a strike, pin the striker in the root's space** and give every in-air clip the same rise, or the held limb drifts while the game mixes.
- **Check the game's reach numbers against what the limb can honestly reach.** A reach the limb cannot make is drawn as a miss that counts as a hit. Change the number (and say so) rather than stretch the leg.
- **The last frame before the hit counts must be short of where the victim rests,** or the limb is inside him for a frame before he reacts. The approach of a thrust is the contact pose pulled straight back along its line.
- **A hand held on the chest is placed from the chest,** and a knuckle target nearer than about 0.33 m to its own shoulder folds the arm into the ribs.

## Blows the rules stop or delay

The game shows the frame the rules are on, and the rules know nothing of guards or of a jumper who is still too high. Give the game numbers for those cases instead of playing the clip through a body:

- **Blocked blows:** per attack, guard (standing, crouching) and distance, measure the first frame on which the striking limb comes within 1 cm of the guard: once against the guard as it is held, once against frame 1 of the block reaction. The game holds the attack on that frame while it is active, then lets it come back. Without this every blocked kick passes through the forearms.
- **That frame is not a straight line over the distance.** Measured at the nearest and the furthest opponent only and mixed, a jab stopped up to a whole frame early in between (5 to 9 cm short of the guard). Measure it on a grid (9 distances for a blow on the ground, 5 heights by 5 distances for one in the air) and let the game read the table.
- **Measure nearness only.** A test for "inside" with surface normals gives false alarms beside every open edge, fold and thin double shell, even on a closed body. A limb that enters a body still crosses its surface, so a coarse scan in time and a bisection on the distance find the first touch.
- **A blow that is out before the rules can count it** (pressed early in a jump) is held one frame short of contact until they can.
- **After a jump attack lands, freeze its height mix** for as long as the limb is held out. The attacker keeps falling, and a mix that follows him sweeps the limb down through the opponent.

## A victim who crouches

- **Hit in his crouch, he stays down.** With only standing reactions he springs up to full height for the hit stun, and the next low blow lands on a picture that is not there. Give the crouch its own reactions (struck low, struck from above), each starting from the crouch the blows were aimed at.
- **A blow that throws a croucher** gets one held picture of him struck in the crouch for the hit stop, and the fall is joined at the first frame on which its hips are as low as the crouch. Played from its first frame, the fall stands him up first.
- **Attacks from the air are aimed again for a croucher:** the rules take him to be lower by a fixed drop, so the clips are shifted by that drop and their stop tables measured again.
- **Check which frames the rules allow.** An attack from the air reached a croucher only in the last part of the fall (its reach downward less the crouch drop): a test that pressed earlier missed, and the reaction was never shown.
- **Reactions with a folded body need their own limb check.** In the crouch a knocked arm passes its own knee between two keys: print the least distance between limb groups on every frame, not only on the keys, and turn the elbow out with the pole.

## Falls and landings

- **One knockdown per blow that throws, one for a hit in the air, one crumple** for a light blow that takes the last health. All of them reach the same lying pose on the same frame and share one get-up, so the game needs one number.
- **A fall from the air is authored from one height on one curve,** and the game scales the height. The clip cannot know how high he was.
- **The arms land after the body.** Thrown on his back, the wings (or a cape, or hair) are flat on the floor first, then the back, then the arms drop onto them. Arms that slap the floor first pass through membranes that are still in the air.
- **A hanging part must be swung clear before the hips come down.** A tail left behind a fighter who falls on his back stands under him like a prop (a straight rod from hips to floor), and a control that lets it hang as dead weight does the same while he is in the air. Whip it out to the far side during the first frames, keep it stiff while he is airborne, and let it go limp only from the landing.
- **Arms that keep their place on a chest that tips onto its back end up pointing at the sky.** Give a thrown body's arms in the world's directions (trailing in front of him, where he came from) and turn them into the chest's space per key.
- **A fall is a different clip from a throw:** the dropped fighter folds where he stands, the thrown one leaves the floor. Using one for the other reads wrong at once.
- **A landing after a jump is its own short clip** that ends in the stance; fading from the last air frame to the idle makes him slide into place.

## Walks and held loops

- **Print a tail's side profile before calling it curved.** "It has an S in it" was written into the notes for a tail whose joints, printed (x, y per joint from the side), lay on one straight diagonal with the tip 20 cm over the floor; the reviewer called it a rod. Bends of thirds that look large as numbers can cancel. Print the joints for each candidate and pick the one whose last third lies on the floor.
- **What every move inherits must itself be the good shape.** The idle's tail was fixed into an arc while the stance's base tail (the start of every attack, walk and reaction) stayed the straight diagonal: every attack began by straightening the tail, and the reviewer saw "a rod in every kick". Fix the shared base, then let the idle add to it; after changing one clip's look, grep for the base it should have come from.
- **Held loops need motion the camera can see.** Breathing of 8 mm and wing moves of 2 degrees were called "frozen" by a reviewer who saw the loop at game size; 14 mm, 5 degrees and a wave that runs down the tail in the picture's plane (up and down, not toward the camera) read as alive. Sideways sway is invisible from the side.
- **Wings on a bent back follow the stance's silhouette, not the back.** Laid back over the tail in the crouch they were a flat sheet with hooked tips; raised behind the bent back as in the stance they read as wings.
- **Pin the planted foot in the world, by a layer over the keys:** the root moves at the speed the rules give, and the layer takes that travel out of the planted foot every frame. Keys alone leave it sliding by a centimetre a frame.
- **Walking backward, the swinging shin passes outside the planted one** (3 to 4 cm wider), or the shins cross for one frame.
- **A pose the menu shows from the front** needs its hands clear of the hips from the front: a hanging hand that is fine from the side stood in the hip plate.
- **Measure two fighters at the nearest distance the rules allow, in every pose they can hold there** (idle, crouch, guards, walks). A mirror match puts both lead fists at the same height and depth: a guard that reaches more than half that distance in front of his own root stands inside the opponent's. Here the idle's lead iron reached 0.545 m with the fighters 1.0 m apart.
- **Bring a guard back with the body, not with the elbow.** Pulling the fist 6 cm nearer on the arm alone folded the forearm into the chest (elbow under 50 degrees). Standing the whole upper body 3 cm back in the held loops and the fist 1.5 cm nearer kept the arm's shape. Keep the change small: the reactions start from the stance the blows are aimed at, and a fighter who waits far behind it jumps toward the blow on the frame it lands.
