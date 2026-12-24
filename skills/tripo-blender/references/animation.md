# Animation

Example scripts (dragon, `fighting_rpg/Art/Dragon/build`): `figure.py` (posing, reaching and skinning on plain numbers, many frames at once), `mocap.py` (captures onto the figure), `moves.py` (the toolkit), `strikes.py`, `acting.py` (hit reactions), `movement.py` (the rest), `export.py` (to the game), `look.py` (pictures of poses).

The user wants attacks that look painful and reactions that look as if the hit really landed. Animations and how they read are a key part of the game: realistic, very visual, and checked against references.

## The route that worked: captures, then acting, then the game finishes it

The dragon's moves were made twice. Posed by numbers from descriptions, 49 moves took a day and a half and the user found the poses "just off". Made again from motion capture they took a few hours and read as a man fighting. So:

- **Everything a martial artist does comes from a capture:** stance, steps, punches, kicks, getting up, victory. Free sets that may be used in a commercial game: ACCAD's Open Motion Project (martial arts takes, CC BY 3.0, credit required) and CMU's database (free, credit asked; falls and get-ups). Check the licence before downloading and keep the takes used, with their credit, in the project.
- **Carry whole-bone turns, not joint angles,** from the capture to the figure: the turn of each bone in the world relative to a standing frame of the same actor. Lengths stay the character's own, then the feet are planted again by reaching.
- **What no capture has is being hurt.** Hit reactions are acted: a few channels (hips, pelvis, trunk, head, each hand, steps, jaw, brow) with keys, and springs that give every part its own lag and overshoot. The hand goes to the struck place, named on the body ("cheek_L", "ribs_R"), not to a typed point.
- **A retimed capture keeps its own rhythm.** Move the contact to the rule's frame by stretching the wind-up and the recovery, never by speeding up the last frames before contact beyond what the capture did by much.
- **A miss is a move of its own:** the same strike carried on past the target, weight over the front foot, a catch step, arms late. It is what tells the player that he is open, so it must differ in outline from a recovery.
- Show held poses (crouch, guard) in one sheet before animating from them. **A crouch folds at the hips, not in the back** (pelvis tipped forward 30 degrees, spine bent only 16, hips back over the rear heel, head up), and **a guard hangs from the elbows** (elbows down over the ribs, forearms upright, fists at the brow just in front of the muzzle).
- Look for references online too: technique breakdowns, fighting game animation write-ups, medical descriptions of what a blow does (a liver shot folds a man a moment after it lands).
- Agree a time budget and stop at it with what is open written down. No open-ended reviewer loop.

## How moves are written

- **As numbers on the skeleton** (turns per bone and frame, hips), in the game's metres, solved for all frames at once with numpy. All 56 moves of the dragon build in half a minute, so a change is seen at once.
- **Each move once,** aimed at an opponent at the distance the rules give. The game steers the last centimetres (next sections). Two versions per attack (near and far) and mixing them was given up: it doubled the work and still missed in between.
- **The game shows the frame the rules are on,** so the animation can never drift from the fight.
- **Hand targets scale with the arm.** A body with shorter arms makes the same gesture nearer its shoulder.
- **Hips are an offset from rest, not a height,** or a pose copied between moves floats. Print the lowest point of the skin per move: it must be the floor.

## Contacts

On the contact frame, print where the striking part is and where the struck part of the opponent is, on the skin. Name the striking part by what really lands: big knuckles, instep, **ball or heel of the foot**. A front kick aimed with the instep landed with the toes through the belly.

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

- **Steer in the game, over the last frames.** From about 8 frames before contact the game moves the striking hand or foot towards the struck place on the opponent as he is drawn on that frame, bending the limb (and a little of the trunk) to reach it. Every blow of the dragon then lands within 5 cm at any distance, most within 1 cm, with one version per attack and no tables.
- **The opponent is posed first, then the attacker,** or he aims at where the other one was a frame ago.
- **On the contact frame the victim is already hurt:** about 70 % of the turns of his reaction and 50 % of the way of his hips, and half of that when he was in the middle of a move of his own. With 15 cm of the way he still looked on guard for the whole freeze, and two reviewers read every hit as a touch. The fist is steered to where the face is in that pose, so it does not hang in the air.
- **Decide the angle of the limb at contact, and take the distance from it.** Straight blows and kicks land at 150 to 165 degrees, hooks at 90 to 108. Compute how far forward the blow lands at that angle (a bisection on the skeleton) and write that distance into the rules. Distances chosen first gave folded arms and knees at every contact.
- **To close the last gap, slide the whole body and let the limb find only the rest.** Reaching with the limb alone folds or overstretches it. In the air the body may also go up and down with the blow; on the ground only a part of it, because the feet stay.
- **A blow needs room.** Two bodies nearer than about 40 cm cannot show any strike, wherever the fist ends: let the rules refuse it.
- **A head kick by short legs tips the pelvis back and leans the trunk away,** and goes to the side of the neck. Driving the hips forward to reach the cheek gave a vertical split, chest to chest.
- **Aim at a place on the skin that moves with the bone,** never at the bone's joint.
- **Check the rules' distance against what the limb honestly reaches** and change the number, not the leg.
- **Test it:** a test plays every combo in the real scene and asks how far each blow is drawn from its mark. It caught what pictures did not.
- **A hand held on the chest is placed from the chest,** and a knuckle target nearer than about 0.33 m to its own shoulder folds the arm into the ribs.

## Blows that are blocked, and blows from the air

- **A blocked blow is steered to the guard** (the forearm it would meet first) by the same code, instead of to the body. Nothing has to be measured per attack and distance.
- **In a jump attack the limb stays out** while the rules can still count it, and is steered on the frame they do. The rules only let it hit when the opponent is really within the limb's reach.

## Falls and getting up

- **One fall per kind of blow** (straight, hook from each side, uppercut, belly, swept). The head and trunk whip first and the feet leave the floor last; tipping back must be well under way within 6 frames of the freeze or it reads as a jump.
- **He lands on the shoulder or the side and rolls to his back always the same way,** so that one lying pose and one getting-up clip serve every fall. Limbs fall faster than real gravity after the body lands (about 1.9 times), or they float.
- **Clamp the feet to the floor in the game,** also in falls: hips let down for a duck or a fall push the ankles under it.
- **Getting up takes a whole second** with a hand planted behind the hip. At 50 frames and arms in the air it popped.
- **Wings bent over and lying need poses of their own.** Search the wing controls by script for the pose with the least mesh under the floor, each wing alone.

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
