# external-memory

A Codex skill that scaffolds and maintains a small set of markdown files at
the root of a repo, so AI coding agents (Codex, Claude Code, Cursor, Aider,
Gemini CLI...) can pick up exactly where the last session left off.

Based on the "external memory" pattern from Anthropic's Claude Code best
practices material, adapted for Codex skill invocation and Mike's workflow.

---

## Why?

Every new AI coding session starts cold. The model can read your code, but it
doesn't know:

- What you tried yesterday that didn't work.
- What's pending vs done.
- Which tests, lint, and smoke checks actually catch regressions in this repo.
- The norms you've established ("don't touch sshd_config", "no force-push",
  "we use rclone, not duplicity").

The pattern: **split that context across four small, focused files**, with a
canonical filename that every modern agent tool can read.

---

## The pattern

| File | Role | Lifespan |
|---|---|---|
| **AGENTS.md** | Canonical. Repo norms, tech stack, gotchas, conventions. | Stable. Edit rarely. |
| **PLAN.md** | Work by horizon (Now / Next / Later / Blocked) + definition of done. | Edit as work lands. |
| **PROGRESS.md** | Per-session log (Done / In progress / Next / Notes for future me). Newest on top. | Append-only. |
| **VERIFY.md** | Exact commands that prove things work (lint, tests, smoke). | Edit when a new check earns its keep. |
| **CLAUDE.md** | 3-line pointer to AGENTS.md (Claude Code reads this filename). | Set once. |
| **GEMINI.md** | 3-line pointer to AGENTS.md (Gemini CLI reads this filename). | Set once. |

`AGENTS.md` is the [cross-tool standard](https://agents.md). The pointer files
exist so every tool finds the same content under its expected filename.

---

## Installation

For Codex, install the skill into:

```bash
~/.codex/skills/external-memory/
```

From GitHub:

```bash
rm -rf ~/.codex/skills/external-memory
git clone https://github.com/mcruzae/codex-external-memory.git ~/.codex/skills/external-memory
```

Restart Codex after installing or updating skills.

To update later:

```bash
cd ~/.codex/skills/external-memory
git pull
```

---

## Usage

Invoke the skill in Codex with `$external-memory` in any repo. The skill detects
state and dispatches automatically; you can also name a mode explicitly:

```text
$external-memory
$external-memory init
$external-memory migrate
$external-memory update
$external-memory harvest
$external-memory check
```

### Typical workflows

**New project, fresh repo:**

```text
$external-memory
# init mode scaffolds the 6 files
# fill in the _TODO_ markers, then commit
```

**Existing repo with CLAUDE.md or another agent file:**

```text
$external-memory migrate
# review the new AGENTS.md, then commit
```

**Mature repo, want to back-fill the running log:**

```text
$external-memory harvest
# default: last 90 days, capped at 12 weeks
```

**After landing a chunk of work:**

```text
$external-memory update
# drafts a PROGRESS entry, ticks PLAN items, updates VERIFY when needed
```

**Every few weeks or before a handoff:**

```text
$external-memory check
# audits stale entries, broken refs, PRD drift, tech-stack drift, and pointer drift
```

---

## Modes

### `init`

Scaffolds the six files in a repo that has none of them. Reads PRD/spec docs
first when present, then README/package files/verify configs/git history to
customize the templates. Doesn't fabricate content; leaves `_TODO_` markers
where it can't infer something.

### `migrate`

Detects an existing `CLAUDE.md`, `GEMINI.md`, `AGENT.md`, or `.cursorrules`
with substantive content. Lifts the content into `AGENTS.md`, replaces the
source file with a 3-line pointer, and scaffolds any missing companion files.

### `update`

Reads `git log` since the most recent `PROGRESS.md` entry, drafts a new
per-session entry, ticks completed `PLAN.md` items, and appends to `VERIFY.md`
if new checks emerged. Shows the diff; doesn't commit.

### `harvest`

Bootstraps `PROGRESS.md` from existing git history. Useful when adopting the
pattern mid-project. Clusters commits by week and caps at roughly 12 entries by
default so the file stays readable.

### `check`

Deep audit:

- `PROGRESS.md` stale (>30 days since last entry)
- `PLAN.md` items referencing files that no longer exist
- `VERIFY.md` commands referencing missing binaries or scripts
- AGENTS.md tech-stack table drift vs actual manifests
- PRD drift vs AGENTS.md / VERIFY.md
- `PROGRESS.md` "Next:" items that never became `PLAN.md` entries
- Pointer files that have grown beyond 10 lines

Reports findings as a numbered list; doesn't auto-fix.

---

## Conventions the skill enforces

- **AGENTS.md is canonical.** CLAUDE.md and GEMINI.md stay as 3-line pointers.
- **PROGRESS.md is short.** One entry per work session, one line per bullet.
- **No auto-commit.** The skill writes files; you commit.
- **Don't fabricate norms.** If something can't be inferred, leave a `_TODO_`
  marker for the human.

---

## License

[MIT](LICENSE)
