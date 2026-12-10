---
name: wrapup
description: End-of-session full distribution sequence — capture → save-session → commit & push source repos → ingest bundle → publish_repos → GitHub Pages → LinkedIn draft (queue only, never posts). Run at every session wrap or topic pivot. /wrapup captures the last assistant response; /wrapup [note] captures your note as the closing session summary. Add --dry-run to preview without writing or publishing.
---

You are executing the wrapup skill. This is the full end-of-session sequence. Run all steps in order. Confirm each step before proceeding to the next. Do not skip any step.

## Detect dry-run mode

Check whether `--dry-run` appears anywhere in the invocation arguments.

- **Dry-run mode:** do not write any files and do not publish. Show what each step *would* do instead.
- **Live mode:** execute all steps for real.

If dry-run mode is active, prefix every step confirmation with `[DRY RUN]` and print the final summary as:
`/wrapup dry-run complete — nothing written or published`

---

## Step 1 — Capture

Write (or preview) a timestamped entry to `~/repos/pillars/capture/inbox.md`.

**Determine the capture mode from the invocation arguments (ignore `--dry-run`):**

- **No arguments:** Capture the immediately preceding assistant response in full.
- **With text:** Capture the user's text as the closing session note. Append a one-sentence context note describing the session topic.

**Entry format:**
```
## [YYYY-MM-DD] — [2-4 word topic tag]

[captured content]

*context: [one sentence — what was being discussed when this was captured]*

---
```

Use today's date. Derive the topic tag from the session context.

**Live:** Read `~/repos/pillars/capture/inbox.md`, insert the new entry immediately after the header line (before all existing entries), write the full file back.

**Dry-run:** Print the entry that would be written. Do not read or write the file.

Confirm in one line: `Step 1 done — captured to inbox.md ([topic tag])`

---

## Step 2 — Save session

**Live:** Invoke the save-session skill using the Skill tool (`skill: "save-session"`). Wait for it to complete before proceeding.

**Dry-run:** Print `[DRY RUN] Step 2 — save-session would run here`. Do not invoke the skill.

Confirm in one line: `Step 2 done — session saved to memory`

---

## Step 3 — Commit & push source repos

Get milestone work into **git** — not just the rsync'd website. `publish_repos` (Step 5) only rsyncs files to the web server; without this step, finished work reaches wholesystemsmodel.org but never git.

**Ground rule (John's workflow):** `/wrapup` runs ONLY at a milestone — a clean, complete point. Commits are John's deliberate decision; there are **no half-finished commits** and you **always ask**. So this step NEVER blanket-commits (`git add -A` is forbidden here) — it surfaces uncommitted work and asks John what, if anything, to commit.

Source repos: `~/repos/pillars`, `~/repos/vivify-operators`.

**Live:** For each repo, in order:
1. Run `git -C <repo> status --short`.
2. If there are uncommitted changes: list them and **ask John** whether/what to commit and with what message — commit only the paths he confirms (`git -C <repo> add <paths>` + `git -C <repo> commit`). Never `git add -A`, never invent a message for a half-finished pile. If he says leave it, leave it uncommitted.
3. If the branch has an upstream (`git -C <repo> rev-parse --abbrev-ref '@{u}'` succeeds) and is ahead (`git -C <repo> log '@{u}..' --oneline`): run `git -C <repo> push` and show the output.
4. If the repo is clean, note "clean" and continue.
5. If any commit or push fails, report the error and continue to the next repo — do not abort the whole wrapup.

**Dry-run:** For each repo, show `git -C <repo> status --short` and state what is uncommitted (would need a commit decision) and what would push. Do not commit or push.

Confirm in one line: `Step 3 done — source repos committed & pushed` (note any left uncommitted by John's choice, or clean).

---

## Step 4 — Refresh the ingest bundle

Build the bundle BEFORE publishing, so Step 5 ships this session's bundle rather than the previous one. Rebuild the LLM-ready bundle so this session's work can reach an outside model without hand-assembly. The bundle is built from vivify-operators and written outside `~/repos`, so it can never become store input.

**Skip condition:** if the session changed no code, docs or field inferences in vivify-operators (memory-only or conversation-only work), print `Step 4 skipped — nothing changed in vivify-operators` and continue.

**Live:** run `make_ingest`. The default `small` profile is the instrument plus its measurements at roughly 90K tokens, and it omits `raw_text`, so verbatim third-party case text is not shipped outward. Report the filename, size and token estimate.

Use `make_ingest --profile core` when the recipient needs the tests, the per-operator files and the full field slice; `full` only when asked for it.

**Dry-run:** run `make_ingest --dry-run` and print what would be built. Do not write.

Confirm in one line: `Step 4 done — ingest bundle refreshed (<filename>, ~<N>K tokens)` (or the skip line)

---

## Step 5 — Publish to wholesystemsmodel.org

**Live:** Run `publish_repos` via Bash. Show the output. If publish_repos is not found or fails, report the error and stop — do not silently continue.

**Dry-run:** Run `publish_repos --dry-run` via Bash to show what would be synced without transferring anything. Show the full output.

Confirm in one line: `Step 5 done — published to wholesystemsmodel.org`

---

## Step 6 — Push robolawyer-tm.github.io to GitHub Pages

The robolawyer-tm.github.io repo is served directly from GitHub — rsync alone does not update it.

**Check state first** by running `git -C ~/repos/robolawyer-tm.github.io status --short` and `git -C ~/repos/robolawyer-tm.github.io log @{u}.. --oneline 2>/dev/null`.

**Live:**
- If there are uncommitted changes: warn the user, list the files, skip the push — do not commit automatically.
- If there are commits ahead of origin: run `git -C ~/repos/robolawyer-tm.github.io push` and show the output.
- If already up to date: note it and continue.

**Dry-run:** Show the git status and how many commits would be pushed. Do not push.

Confirm in one line: `Step 6 done — GitHub Pages pushed` (or `Step 6 skipped — [reason]`)

---

## Step 7 — LinkedIn draft (queue only — NEVER post)

Distill this session's milestone into a LinkedIn-ready draft and write it to the queue. This step **drafts only**: posting to LinkedIn is always John's deliberate manual act (or a separate reviewed-draft command he runs himself). No step of wrapup ever publishes to LinkedIn.

**Skip condition:** if the session produced no outward-facing milestone (pure housekeeping, internal refactors, memory-only work), print `Step 7 skipped — no outward milestone` and continue. A queue entry must earn its place.

**Live:** Write `~/repos/dist_files/linkedin/YYYY-MM-DD_<slug>.md` (today's date; short kebab slug from the milestone). File format:

```
# LinkedIn draft — [date] — [milestone name]
status: DRAFT — not posted

[the post text]

---
suggested link: [wholesystemsmodel.org page or blog post, if one fits]
hashtags: [3-5, lowercase]
source: [one line — which session/capture entry this distills]
```

**Voice rules for the post text (all mandatory):**
- **Layer-1 real-name voice** — written for clients, investors, and professional peers. Intent and outcome only; a smart non-specialist must understand every sentence.
- **No insider vocabulary.** Forbidden without inline plain-language translation: operator names, coordinate/dimension jargon, internal file names, project codenames, tension/delta terminology. "The instrument recognized two wrongful convictions as the same structural event, from coordinates alone" — not "cross_scale linked them on all 6 dims."
- **Derived voice for purpose** — capabilities are things the work *can be read for*, never what it "exists to do"; no product pitch, no definite-purpose claims (the goal is deliberately under-defined; do not let the draft ration-reduce it).
- **Concrete over grand** — one real, checkable result beats three adjectives. Claims made must be true of running code.
- **150–250 words.** First sentence must stand alone as the whole story.

Print the full draft in the transcript so John can read it immediately.

**Dry-run:** Print the draft that would be queued. Do not write the file.

Confirm in one line: `Step 7 done — LinkedIn draft queued (<filename>)` (or the skip line)

---

## Final summary

**Live:** `/wrapup complete — captured · saved · committed · bundled · published · pushed · drafted`

**Dry-run:** `/wrapup dry-run complete — nothing written or published`

# llm: claude-sonnet-4-6 | 2026-05-18 | repos/.claude/skills/wrapup/SKILL.md | created — end-of-session distribution skill chaining capture, save-session, publish_repos
# llm: claude-sonnet-4-6 | 2026-05-18 | repos/.claude/skills/wrapup/SKILL.md | added --dry-run mode — skips file writes and save-session, runs publish_repos --dry-run
# llm: claude-sonnet-4-6 | 2026-05-18 | repos/.claude/skills/wrapup/SKILL.md | added Step 4 — git push robolawyer-tm.github.io to GitHub Pages; warns on uncommitted changes, skips if clean
# llm: claude-opus-4-8 | 2026-07-10 | home/.claude/skills/wrapup/SKILL.md | added Step 3 — commit & push source repos (pillars, vivify-inferences, vivify-operators) before rsync; fixes finished work reaching the website via rsync but never being committed to git; renumbered publish->4, github.io->5
# llm: claude-opus-4-8 | 2026-07-10 | home/.claude/skills/wrapup/SKILL.md | Step 3 no longer auto-commits — wrapup runs only at a milestone, no half-finished commits, always ask; surfaces uncommitted work and asks John what to commit (git add -A forbidden), then pushes what is committed
# llm: claude-fable-5 | 2026-07-19 | home/.claude/skills/wrapup/SKILL.md | added Step 6 — LinkedIn draft to ~/repos/dist_files/linkedin/ queue (Layer-1 real-name voice, derived-voice discipline, no jargon; drafts ONLY, posting stays John's manual act); final summary gains "drafted"

<!-- llm: claude-opus-5 | 2026-09-13 | home/.claude/skills/wrapup/SKILL.md | dropped vivify-inferences from the source repos: it is a frozen ancestor, no longer written to or published from -->

<!-- llm: claude-opus-5 | 2026-09-13 | home/.claude/skills/wrapup/SKILL.md | added Step 7 — refresh the LLM ingest bundle via make_ingest (small profile, ~90K tokens, raw_text omitted); final summary gains "bundled" -->

<!-- llm: claude-opus-5-5 | 2026-10-16 | home/.claude/skills/wrapup/SKILL.md | ingest bundle moved to Step 4, before publish (was Step 7, after it), so each wrapup publishes its own bundle; publish/pages/LinkedIn renumbered 5/6/7 -->
