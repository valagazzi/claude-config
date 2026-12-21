# Driving Unity without its window

## Commands

Find the editor under `C:/Program Files/Unity/Hub/Editor/<version>/Editor/Unity.exe`; the version is in the project's `ProjectSettings/ProjectVersion.txt`.

| Task | Command (from the project folder) |
|---|---|
| Run an editor method | `Unity.exe -batchmode -projectPath . -executeMethod Class.Method -logFile <log> -quit` |
| Run tests | `Unity.exe -batchmode -projectPath . -runTests -testPlatform EditMode -testResults <xml> -logFile <log>` (no `-quit`; `PlayMode` for the other set) |
| Build the player | An editor method that calls `BuildPipeline.BuildPlayer`, run as above |

- Wrap each in a small shell script kept in the scratch folder: wait until no `Unity.exe` runs, run, print the exit code, then print only the lines of the log that matter (`error CS`, `Exception`, and the project's own `Debug.Log` markers such as "Dragon: built").
- Match the process name exactly: `Unity.exe` is the editor; a lowercase `unity.exe` helper can be running while no editor is.
- A run takes minutes. Chain several (assets, pictures, tests, build) in one background command and read the summary when it finishes.
- If the test result file is missing, the code did not compile: search the log for `error CS`.
- Do not pass `-nographics` to a method that renders pictures.

## Editor methods

- Every task is a `public static void` method in an `Editor/` script with a `[MenuItem]`. The same code then runs from the command line for Claude and from a menu for the user.
- Log one clear line at the end (`Debug.Log("Dragon: built")`), so success can be read from the log.
- Private serialized fields are set through `SerializedObject.FindProperty(name)` and `ApplyModifiedPropertiesWithoutUndo`. A small helper that takes field and value pairs keeps the setup scripts short.
- `PrefabUtility.SaveAsPrefabAsset` makes the prefab anew, so the data asset that points at it must be pointed again in the same method.
- Materials: load the existing asset and copy a fresh material's properties over it, rather than deleting and creating, so its identity and every link to it survive.
- A new asset gets Unity's default import settings. For a texture beside an existing one, copy the existing `.meta` and change only its `guid`, or the new one is imported smaller and blurrier.
- C# files in the project may use Windows line endings while git stores Unix ones. When patching a file by script, keep its line endings, and compare with `git show` only after making both sides the same.

## Review pictures by code

Screenshots of the editor are not possible and not wanted. Instead:
- Render a camera into a texture at twice the size, shrink it, read the pixels and write a PNG. Put several views into one sheet, so one picture answers the question.
- Drive the real game code for the pictures (step the real fight rules, call the real view), so they show what the game shows, not a mock-up.
- For several poses within one editor frame set `SkinnedMeshRenderer.forceMatrixRecalculationPerRender = true`, or every tile shows the same pose.
- In batch mode bones only move when something is rendered: render once (even a 16-pixel picture) before reading a bone's position.
- Keep the picture methods in the setup script next to the build method: `Pictures` (skins, poses), `CriticPictures` (large single views for a reviewer), a menu picture, move sheets per attack. When a model changes, check that the methods still frame it and still reference poses that exist.

## Builds

- Delete the old executable before building, so a failed build cannot be mistaken for a new one.
- Refuse to build while the game is running: its files are locked.
- In batch mode end with `EditorApplication.Exit(ok ? 0 : 1)`.
- Read "Build Succeeded" and the size from the log, and tell the user the path of the executable.
- A build rewrites some pipeline and project settings files. Look at `git status` afterwards and say what changed, so it does not surprise the next diff.

## Order after a change to a character or the game

1. Export from Blender (if the character changed).
2. The method that builds the character's prefab and materials.
3. The method that builds the scene and renders the pictures.
4. EditMode tests, then PlayMode tests.
5. The player build.

Run them as one chain in the background and report all five results.
