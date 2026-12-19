# claude-config

My global Claude Code instructions and skills.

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
