# Project structure, characters, UI and tests

## Three folders, knowledge flowing one way

- **Rules** (`Assets/Combat` in the fighting game): plain C#, an assembly definition with `noEngineReferences: true`, whole numbers only, one step per 1/60 second. It knows nothing of Unity.
- **Game** (`Assets/Game`): the Unity side that runs the rules, reads input, shows menus and effects.
- **Characters** (`Assets/Characters`): models, shaders, import rules. It knows nothing of the game.

Rules know nothing; Game knows both; Characters know nothing. What this bought: 30 rule tests that run in a moment, results that are the same on every machine (online play stays possible), and frame data that a test can assert.

Give the Game folder its own assembly definition too. Without one, its tests have to reach its classes by reflection.

## The view is a function of the state

- The game steps the rules in `FixedUpdate` and, in `LateUpdate`, shows a position blended between the last two steps, so motion is smooth at any refresh rate.
- A character's view has one job: `Show(fighter, opponent, position)` every frame. The rules never draw and the art never decides anything.
- Effects (shake, sound) listen to events raised by the rules, such as a hit landing. The rules never read them back, so the feel can change freely.
- **Tell the views about hits too** (the same event, a virtual `Hit(attacker, defender, attack, blocked)` on the view's base class). The state alone cannot say which blow knocked him down, whether he was in the air, or on which frame the attacker's blow met a guard. A view that knows can choose the reaction and the frame; it still never changes the rules.
- A tool that reads the view by reflection (a review harness reading `Showing` and the `moves` array) is a contract: keep those names when the view is rewritten.

## Characters as data

- Each character is a data asset (a ScriptableObject) with a display name and a view prefab, listed in one roster asset. Menus build one card per roster entry.
- Swapping the grey placeholder for the animated dragon, and later replacing the dragon's model twice, touched no fight code. Adding a second version of a character was only a second roster entry.
- This works as long as bone names and clip names stay the same between models.
- Moves and their numbers start shared by all characters in code. Turn them into per-character data when a second real character arrives, not before.

## Importing a character

One `AssetPostprocessor` for the characters folder sets, for every model:
- Rig type Generic. Humanoid converts every pose and has no place for a tail.
- "Bake Axis Conversion" off: on, models from Blender face backward.
- Animation compression off: every frame is keyed on purpose.
- Normals imported (they are prepared in Blender), tangents none, materials none, hierarchy preserved.
- Stored clip settings emptied on every import. Unity otherwise keeps the old bone list, and bones added later never move: the fists stayed open for hours because of this.

Scale: `globalScale = game height / model height`, fixed once per character and kept when the mesh changes, so reach stays the same.

## Playing animations

- All of a character's moves are one clip at 60 frames per second, with a small text file listing each move's name, start, length and whether it loops.
- The view plays it through a `PlayableGraph` that is updated by hand: it sets the clip's time to the frame the rules are on. Hit stop then freezes the animation for free and the picture can never drift from the rules.
- Each attack on the ground exists for the nearest and the furthest opponent. The view mixes the two by the real distance while the attack starts up, then holds the mix.
- An attack in the air exists four times (near and far, from high and from just over the floor), mixed by distance and by height, and the view moves the model by a small measured table so the mix lands exactly. While the rules cannot count the blow yet (too high) the view holds it one frame short; after it lands the height mix is frozen while the limb is out.
- A blocked blow is held on the frame its limb meets the guard (a measured table per attack, guard and distance), not played through the forearms.
- **Pace the blow to the rules.** The rules count a hit on the first active frame the opponent is in reach, which is not always the frame the clip's limb arrives on. When the rules will count it later than the clip would arrive (the opponent still too high or too far), the view throws the blow later: it starts slower and still arrives at full speed, with its contact frame on screen on exactly the frame the hit is counted. Played at the clip's own speed the limb waits inside or in front of him.
- **The frame a hit is counted on is shown unmixed:** the attack's contact frame and frame 1 of the reaction, no fade between moves on that frame. The hit stop freezes exactly this pair, and the pair is what was authored and measured.
- **A fighter hit in his crouch keeps his own reactions** for as long as the rules say he is crouching; when he lets go during the hit stun the view fades him up. A blow that throws him shows one held picture of the struck crouch during the hit stop, then the fall from the frame the file names as its low start.
- The reaction comes from the hit event: one clip per blow, one for a hit in the air (drawn on a fixed falling curve from his height, whatever the rules' own fall), a crumple for a light blow that ends the round, whose frozen frame is frame 1 of that blow's normal reaction.
- The tables travel in the same text file as the moves (extra lines with a keyword first), and the editor script that builds the prefab serializes them onto the view. Lines the old parser does not know must be filtered out of the list of moves.
- A move that starts again while it is showing (a jump out of a jump, the same blow twice) needs its fade too: watch for the state's frame counter going down.
- Short fades between moves: about 1.5 frames into a hit reaction, 2 into an attack, 6 into idle and walking.
- Set `animator.cullingMode = AlwaysAnimate`, or the model stands unposed until it is first drawn.
- The fighter facing left is mirrored (scale -1 across the screen), not turned, so both keep their chest to the camera. Anything with a side, such as the light direction, must be mirrored with it.

## Shader and skins

- **A Tripo model textured in 4K looks best under a plain shader that keeps the texture:** the painted colour, one soft light per character and a small shine per material (skin, cloth, iron). The cel shader with outline, bands and masks made the same texture look worse, and the user had it removed. Colour skins by mask went with it: a skin is now a swapped piece, which is why the unjoined pieces are kept.
- The shader takes its light direction per character from a component, not from scene lights.
- Blinking is done with real lid bones in the model, sampled from a one-frame blink move at build time, and only while he is idle, walking or in the menu: every other move animates the lids itself.
- Armour and cloth that were cut open or have hidden faces left out are drawn two-sided, or a look into the opening shows a hole.
- Check the render pipeline's anti-aliasing first when edges look rough: MSAA was off in the URP asset for a long time before anyone noticed.
- A cel shader over a semi-realistic painted texture reads as noise, and a fully flat texture loses the anatomy. The texture with shading painted in read best.
- Before blaming the shader for a blurry texture, compare the same view with Unity's Unlit and Lit shaders in one picture.

## UI Toolkit

- Give focus with `schedule.Execute(element.Focus)`: an element that was just shown cannot take focus yet.
- When hiding a menu, `Blur()` whatever had focus, or a gamepad's attack button presses the hidden button.
- While a key is being rebound, swallow the navigation, submit and cancel events at the `TrickleDown` phase, and ignore Esc for a moment after the key is set, or the same press also closes the menu.
- Rebinding to a key that is already used swaps the two keys, so no action is left without one.
- Custom-drawn elements (`[UxmlElement]` with `generateVisualContent`, styled through USS custom properties): remove the base class's own style class or Unity's look shows through, and put the text in a child label because the drawing covers the element's own text.
- For a setting that takes a moment to apply (display mode, resolution), keep the chosen index locally. Reading it back at once shows the old value.
- One settings panel shared by the main menu and the in-game menu. Each option applies at once and saves to PlayerPrefs.

## Tests

- **EditMode, on the rules:** walls and pushing, startup timing, one hit per attack, range and blocking, knockdown and its invincibility, frame advantage, input buffer and trades, jumps and anti-air, the end of a round.
- **PlayMode, on the real scene:** load it, walk in, press each attack, assert that health dropped. Any logged error fails the test.
- Input in a test run needs three things, because no window has focus: `backgroundBehavior = IgnoreFocus` (and all device input going to the game view), state written with `InputState.Change` in `onBeforeUpdate` only for the fixed update, and waiting with `WaitForFixedUpdate`.
- Reading `wasPressedThisFrame` in `FixedUpdate` loses presses. Set the Input System's update mode to process events in fixed update before the scene loads.
- A new roster entry or a changed prefab can break a test that assumed one character: search the tests for the names before changing the roster.

## Where to look (fighting_rpg)

| File | Shows |
|---|---|
| `Assets/Combat/Match.cs`, `Fighter.cs`, `AttackData.cs`, `Combat.asmdef` | Rules without the engine |
| `Assets/Combat/Tests/MatchTests.cs` | Frame data asserted from the design table |
| `Assets/Game/Fight/FightGame.cs` | Fixed steps, blending between steps, input mode |
| `Assets/Game/Roster/FighterView.cs`, `CharacterData.cs`, `Roster.cs` | Characters as data |
| `Assets/Game/Roster/AnimatedFighter.cs` | Frame-exact playback, near and far mix, the four clips of an attack in the air, blows stopped on a guard, reactions chosen from the hit, mirroring |
| `Assets/Game/Fight/FightEffects.cs`, `FightCamera.cs` | Hit feel: camera shake and sounds |
| `Assets/Characters/Editor/CharacterImport.cs` | Import rules |
| `Assets/Characters/Dragon/Editor/DragonSetup.cs` | Prefab, materials and viewer scene built by code; the moves and their tables read from `DragonMoves.txt`; a check of the imported bones against Blender's |
| `Assets/Game/Editor/FightSetup.cs`, `BuildGame.cs` | Scene wiring, player build |
| `Assets/Game/Tests/FightSceneTests.cs` | PlayMode test with simulated keys |
| `Assets/Game/Tests/FightReview.cs` and `Review*.cs`, `docs/architecture.md` | Scripted fights written as strips of frames and contact numbers, for reviewing animation without playing |
| `Assets/Characters/Shaders/Painted.shader` | The fighters' shader: the painted texture, one soft light, a shine per material |
| `Assets/Game/UI/Slab.cs`, `UiTools.cs`, `SettingsPanel.cs`, `Assets/Game/Settings/Option.cs` | UI Toolkit patterns |
