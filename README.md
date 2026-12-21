# claude-config

My global Claude Code instructions and skills.

## Skills

- `cerrar-tarea`: close a task and prepare the move to a new conversation.
- `tripo-blender`: game characters from a Tripo model: concept prompt, Tripo settings, rigging, animation and export in Blender, with the lessons learned.
- `unity-game`: game design and Unity driven from the command line: structure, hit feel, characters, UI, tests and builds, with the lessons learned.

Both character and game skills tell Claude to add new lessons to their `references/` files as they are learned.

## Set up a Windows laptop

Run in PowerShell. If `~/.claude/CLAUDE.md` or `~/.claude/skills` already exist, move their contents here first.

```powershell
gh repo clone valagazzi/claude-config "$HOME\claude-config"
New-Item -ItemType Directory -Force "$HOME\.claude"
Set-Content "$HOME\.claude\CLAUDE.md" "@~/claude-config/CLAUDE.md" -Encoding ascii
New-Item -ItemType Junction -Path "$HOME\.claude\skills" -Target "$HOME\claude-config\skills"
```

## Update

```powershell
git -C "$HOME\claude-config" pull
```
