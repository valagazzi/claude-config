---
name: unity-game
description: Design a game and build it in Unity when Claude drives Unity from the command line (batch mode) instead of someone clicking in the editor - project structure, game rules that can be unit-tested, fight and hit-feel design, importing characters and animations, UI Toolkit menus, review pictures rendered by code, tests and player builds, with the mistakes already made written down. Use whenever the user works on a Unity project or a game's design - game mechanics, a fighting game, menus, settings, shaders, importing a model or animation into Unity, "rebuild the game so I can test", Unity tests or a Unity build - even for a small fix or a quick question.
---

# Unity games

The user plays the game and decides how it should feel; Claude designs with them, writes the code and runs Unity without its window. Nobody clicks in the editor, so everything the editor would do by hand is done by code that can be run again. This skill is the memory of that work.

The working example is the fighting game in `Desktop/Dev/fighting_rpg` (Unity 6, URP, the new Input System, UI Toolkit). If that folder exists on this machine, read its `docs/architecture.md` and `docs/design.md` before designing something similar, and copy its patterns. `references/architecture.md` lists which file shows what.

## Read before working

| Working on | Read |
|---|---|
| Running Unity, tests, builds, review pictures | `references/driving-unity.md` |
| Project structure, characters, animation playback, UI, tests | `references/architecture.md` |
| Rules of the game, how hits feel, menus and settings | `references/game-design.md` |

For the Blender side of a character (rig, animation, export), use the `tripo-blender` skill.

## Rules that hold everywhere

**One Unity at a time.** Only one Unity process may hold a project. Before any batch run, wait until no `Unity.exe` is running; never close one you did not start. When the user has the editor open, ask them to close it or wait.

**Everything is built by scripts that can be run again.** Prefabs, materials, scenes and the links between assets come from static methods in `Editor/` scripts. A value tuned by hand in an asset is lost at the next rebuild, so tune it in the script. After regenerating an asset, link again everything that points at it.

**The rules of the game do not know Unity.** Game logic lives in plain C# in its own assembly with no engine references, steps at a fixed rate and uses whole numbers. Unity only shows the state. This is what makes the rules testable in milliseconds, and what let a character's model be replaced three times without touching the fight.

**The design document and the tests say the same thing.** Numbers that define the game (frame data, damage, distances) are a table in the design document and a test that asserts the same table. Change both together.

**Verify with the cheapest thing that proves it.** Compile errors and test results from the log; positions and angles as printed numbers; pictures rendered by code only to judge how something looks, few and small, at the end of a change. Send long output to a file and read only the errors and the summary.

**"Done" means the user can play it.** After a change that affects the game: build the assets, run the EditMode and PlayMode tests, build the player, and say where it is. Report honestly what was run and what was not: a picture proves a pose, a test proves a hit lands, only playing proves the feel.

**Proof of concept first.** Get the whole loop working end to end with simple pieces (four attacks, generated sounds, one character), let the user play it, and improve from what they notice. Do not build systems for needs that are not on the roadmap.

## Sharing a repository with other sessions

Several Claude sessions often work in the same project at once.
- Each session owns folders (for example, characters in one, fight rules and menus in another). An edit outside your own folders is small and announced to the session that owns the file.
- Leave a hand-over note in the shared notes folder for anything others must know: a changed prefab, a new roster entry, a renamed clip.
- Commit only the files you changed, by path, and only when the user asks. Never stash, reset or switch branches under another session.
- The session that finishes last rebuilds the player.

## Writing down what is learned

Whenever something breaks in a way worth remembering, the user corrects an approach, or a pattern turns out to work:

1. Add it to the matching file in `~/claude-config/skills/unity-game/references/`, as one item: do this or avoid that, because of what happened.
2. If it replaces an older item, rewrite that item. Do not leave two rules that disagree.
3. Keep project facts (this game's numbers, file names, dates) in the project's own `docs/` and notes. Here goes only what will be true for the next game.
4. Tell the user in one line that the skill was updated. Commit the config repo only when they ask.
