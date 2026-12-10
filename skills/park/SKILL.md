---
name: park
description: Park an idea, decision, or parked project note to persistent memory for future sessions. /park [idea] saves to the project memory with auto-detected type. /park [idea] as project|feedback|reference|user sets the type explicitly. Finds an existing memory file to update if one fits, otherwise creates a new one.
---

You are executing the park skill. Your job is to save the user's idea to persistent memory and confirm in one line. Do not discuss or elaborate — just park and confirm.

## Memory path

`/home/john/.claude/projects/-home-john-repos/memory/`

## Determine the content and type

The argument is the idea to park. Extract it from the invocation.

**Type detection** — check for explicit type suffix `as project|feedback|reference|user`:
- If present: use that type
- If absent: default to `project`

**Types:**
- `project` — ongoing work, parked ideas, architectural decisions, future plans
- `feedback` — guidance on how to collaborate, what to avoid or repeat
- `reference` — pointers to external systems, URLs, locations of information
- `user` — facts about the user's role, preferences, background

## Find or create the memory file

1. Read `MEMORY.md` to see what files already exist
2. Check if any existing memory file is a good fit for this idea (same topic/project area)
3. **If a good fit exists:** read that file, append the parked idea as a new paragraph or bullet under a `**Parked:**` section at the bottom of the body
4. **If no good fit:** create a new file named after the topic (e.g., `project_vivify_operators.md`) with this frontmatter:

```markdown
---
name: [short descriptive name]
description: [one-line description — used to decide relevance in future conversations]
type: [project|feedback|reference|user]
---

[parked content]

**Why:** [infer from context if possible, or omit]
**How to apply:** [when this should surface, or omit if not clear]
```

5. If a new file was created, add a one-line entry to `MEMORY.md` under the last existing entry:
   `- [Title](filename.md) — [one-line hook]`

## After writing

Confirm in exactly one line:
`Parked to [filename.md] — [2-3 word topic tag]`

Nothing else.
# llm: claude-sonnet-4-6 | 2026-05-23 | repos/.claude/skills/park/SKILL.md | created — park skill for saving ideas to persistent memory
