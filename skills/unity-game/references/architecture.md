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
- Effects (sparks, shake, sound) listen to events raised by the rules, such as a hit landing. The rules never read them back, so the feel can change freely.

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
- Each attack exists for the nearest and the furthest opponent. The view mixes the two by the real distance while the attack starts up, then holds the mix.
- Short fades between moves: about 1.5 frames into a hit reaction, 2 into an attack, 6 into idle and walking.
- Set `animator.cullingMode = AlwaysAnimate`, or the model stands unposed until it is first drawn.
- The fighter facing left is mirrored (scale -1 across the screen), not turned, so both keep their chest to the camera. Anything with a side, such as the light direction, must be mirrored with it.

## Shader and skins

- One colour texture plus a mask (red = skin, green = cloth). Colour skins repaint the masked areas from dark and light colours by the texture's tone; armour stays as painted.
- The cel shader takes its light direction per character from a component, not from scene lights.
- Eyelids and the blink are drawn by the shader over painted eyes, from a second UV set made at export.
- Outline width comes from the vertex colour's alpha. Hard edges tear an outline open unless it uses smoothed normals.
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
| `Assets/Game/Roster/AnimatedFighter.cs` | Frame-exact playback, near and far mix, mirroring |
| `Assets/Game/Fight/FightEffects.cs`, `HitSpark.cs`, `FightCamera.cs` | Hit feel |
| `Assets/Characters/Editor/CharacterImport.cs` | Import rules |
| `Assets/Characters/Dragon/Editor/DragonSetup.cs` | Prefab, materials and viewer scene built by code; review pictures |
| `Assets/Game/Editor/FightSetup.cs`, `BuildGame.cs` | Scene wiring, move sheets, player build |
| `Assets/Game/Tests/FightSceneTests.cs` | PlayMode test with simulated keys |
| `Assets/Characters/Shaders/AnimeTextured.shader` | Cel shader with repaint, blink and hit flash |
| `Assets/Game/UI/Slab.cs`, `UiTools.cs`, `SettingsPanel.cs`, `Assets/Game/Settings/Option.cs` | UI Toolkit patterns |
