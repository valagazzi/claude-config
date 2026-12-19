---
name: cerrar-tarea
description: Close the current task and prepare the move to a new conversation. Use when the user types /cerrar-tarea or asks to wrap up, save progress or continue in another conversation.
---

# Close the task

1. Find where this project keeps its notes (project memory, `NOTES.md`, a roadmap). If it has none, create `NOTES.md` in the project root.
2. Update the notes with only what a new conversation needs, replacing anything outdated:
   - what was finished
   - what is pending, and the next step
   - decisions made and why
   - known problems
3. If there are uncommitted changes, list them in one line. Commit only if the user asks.
4. Reply with a short opening message, in a code block, that the user can paste into the new conversation. It names the project, the next step and the notes file to read.

Work from what is already in the conversation. Don't re-read files, run builds or take screenshots for this.
