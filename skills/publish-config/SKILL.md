---
name: publish-config
description: Publish whitelisted files from ~/.claude to ~/repos/claude-shareable-config and push to GitHub. Shows a diff and asks for confirmation before committing.
---

You are executing the publish-config skill. Sync whitelisted files from `~/.claude/` to `~/repos/claude-shareable-config/`, show what changed, and ask the user before pushing.

The target repo is **public**. Nothing that names where secrets live, how backups are made, or anything licensed to someone else may reach it.

## Whitelist

Copy these files/dirs from `~/.claude/` to `~/repos/claude-shareable-config/`:

- `CLAUDE.md`
- `commands/` (full directory)
- `skills/` (excluding the paths below)

## Never published

- `settings.json`: it holds the permission list and the auto-mode environment, which names sensitive file locations; it is not synced (the repo keeps its older copy until John decides otherwise)
- `skills/synced/`: Anthropic's own skills, "All rights reserved"; not ours to republish
- `skills/.trash/`: deleted skills kept by the app
- `skills/backup/`: describes the backup routine (encrypted drives, labels, secrets option)

## Steps

1. Copy `CLAUDE.md` to `~/repos/claude-shareable-config/`.
2. Sync `commands/` with `rsync -a --delete`, and `skills/` with `rsync -a --delete --exclude synced/ --exclude .trash/ --exclude backup/`.
3. Run `git -C ~/repos/claude-shareable-config status --short` and `git -C ~/repos/claude-shareable-config diff --stat`, and show both (new untracked files count too).
4. Scan every changed or new file for security detail before asking: `grep -rn -i -E "secret|passphrase|password|private_field|quarantine|star-bridge-private|thumb|LUKS|/dev/sd|token|api[_-]?key"`; show any hit and stop for John's decision.
5. Ask: "Push to GitHub? [y/N]"
6. If yes: add only the paths shown in step 3 (never a path from "Never published"), commit with message `Publish from ~/.claude — YYYY-MM-DD`, push.
7. If no: confirm "Aborted — nothing committed."

## After pushing

Confirm in one line: `Published to claude-shareable-config — YYYY-MM-DD`

<!-- llm: claude-opus-5-5 | 2026-12-10 | home/.claude/skills/publish-config/SKILL.md | settings.json dropped from the whitelist; skills/synced, .trash and backup excluded; security scan before asking; new untracked files shown (John's choice after a sync nearly published secret-file locations and Anthropic-licensed skills) -->
