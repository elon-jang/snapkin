---
name: snapkin
description: Full session parallel cleanup - 2 agents update 2 project docs and commit
argument-hint: ""
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Task
  - AskUserQuestion
---

# Snapkin — Full Session Sync

Run the complete 4-Phase multi-agent session wrap-up. 2 parallel agents update 2 project documents, then commit.

## Phase 1: Dispatch (Data Collection)

### Step 1.1: Collect Git Data

Run these commands to understand what changed this session:

**Step A: Find session baseline** — locate the last snapkin sync commit to diff against the full session, not just the last commit:

```bash
git log --oneline --grep="snapkin session sync" -1 --format="%H"
```

**Step B: Diff from baseline**

- If a snapkin sync commit was found (`$BASE`):
  ```bash
  git diff $BASE --stat
  git diff $BASE
  git log --oneline $BASE..HEAD
  ```
- If no snapkin sync commit exists (first run), fall back to:
  ```bash
  git diff HEAD~5 --stat 2>/dev/null || git diff --cached --stat
  git diff HEAD~5 2>/dev/null || git diff
  git log --oneline --all
  ```

### Step 1.2: Read Existing Napkin Stack

Read these files from the project root (note which ones don't exist yet):
- `CLAUDE.md`
- `LESSONS.md`

Also read `README.md` for context only (do NOT modify it).

### Step 1.3: Build Session Summary

From the git data, write a concise session summary:

```
Session Summary:
- Date: YYYY-MM-DD
- Work: [Main tasks performed — what was built/fixed/changed]
- Files changed: [Key files modified, created, or deleted]
- Key decisions: [Any architectural or design choices made]
```

This summary will be passed to both agents.

---

## Phase 2: Parallel Scribble (Agent Execution)

Launch both agents in a **single message** (2 Task tool calls) for true parallel execution.

**CRITICAL**: Both must be in the same message to run in parallel.

### Agent 1: Historian

```
Task(
    subagent_type="snapkin:historian",
    model="sonnet",
    description="Extract session lessons",
    prompt="""
You are the Historian agent for Snapkin. Update LESSONS.md based on this session.

## Git Diff
{git_diff}

## Session Summary
{session_summary}

## Current LESSONS.md
{current_lessons_md OR "File does not exist yet — create it with the standard template."}

Follow your agent instructions to:
1. Extract lessons from the diff and summary
2. Categorize each as [Error-Fix], [Decision], [Insight], [Domain], [Prompt], or [Future]
3. Check for duplicates against existing entries
4. Add new entries under today's date section (## YYYY-MM-DD)
5. Write the updates to LESSONS.md
"""
)
```

### Agent 2: Auditor

```
Task(
    subagent_type="snapkin:auditor",
    model="sonnet",
    description="Audit conventions and session context",
    prompt="""
You are the Auditor agent for Snapkin. Update CLAUDE.md based on this session.

## Git Diff
{git_diff}

## Session Summary
{session_summary}

## Current CLAUDE.md
{current_claude_md OR "File does not exist yet — create it with a basic structure including Session Context markers."}

Follow your agent instructions to:
1. Update CLAUDE.md conventions (above the SNAPKIN:SESSION_CONTEXT_START marker) with new conventions, dependencies, structure changes
2. Rewrite the Session Context section (between SNAPKIN:SESSION_CONTEXT_START and SNAPKIN:SESSION_CONTEXT_END markers) as a fresh snapshot
3. NEVER include actual secret values — variable names only
4. Remove any outdated information
"""
)
```

---

## Phase 3: Synthesize & Validate

After both agents complete, the orchestrator performs validation.

### Step 3.1: Security Scan

Search both Napkin Stack files for sensitive data patterns:

```
Grep patterns across CLAUDE.md, LESSONS.md:
- API[_-]?KEY|api[_-]?key
- PASSWORD|password|passwd
- TOKEN|token (but not as a general word — look for actual values)
- SECRET|secret
- sk-[a-zA-Z0-9]
- ghp_[a-zA-Z0-9]
- \.env values (KEY=value patterns with actual values)
```

If sensitive data is found: **remove it immediately** using Edit, replacing with `[REDACTED]` or the variable name only.

### Step 3.2: Session Context Structure Validation

Verify CLAUDE.md has correct Session Context structure:
1. `<!-- SNAPKIN:SESSION_CONTEXT_START -->` marker exists
2. `<!-- SNAPKIN:SESSION_CONTEXT_END -->` marker exists
3. Required sub-sections present: Last Sync, Active Work, Blockers, Next Entry Point, Recent Changes, Key Files
4. Date in Last Sync is today's date

Fix any structural issues by editing CLAUDE.md directly.

### Step 3.3: Duplicate Detection

Scan for:
- Duplicate lesson entries in LESSONS.md
- Repeated rules in CLAUDE.md conventions section
- Contradictory information across files

Remove duplicates, keep the more detailed version.

---

## Phase 4: Snap-Commit

### Step 4.1: Stage Files

Only stage Napkin Stack files that exist and were modified:

```bash
git add CLAUDE.md LESSONS.md
```

### Step 4.2: Check for Changes

```bash
git diff --cached --stat
```

If no changes are staged, inform the user: "No documentation changes to commit."

### Step 4.3: Commit

Build a commit message from the session summary:

```bash
git commit -m "docs: snapkin session sync (YYYY-MM-DD) - [1-line summary of session work]"
```

### Step 4.4: Report

Display final summary:

```markdown
## Snapkin Session Sync Complete

**Date**: YYYY-MM-DD
**Commit**: [commit hash]

| File | Section | Status | Changes |
|------|---------|--------|---------|
| CLAUDE.md | Conventions | Updated / No changes | [brief description] |
| CLAUDE.md | Session Context | Rewritten | [session focus] |
| LESSONS.md | — | Updated / No changes | [N new lessons] |

**Next Entry Point**: [from CLAUDE.md Session Context]
```

---

## Error Handling

- If git is not initialized: Inform user, skip Phase 1 git commands and Phase 4 commit
- If no Napkin Stack files exist: Suggest running `/snapkin:snapkin-init` first
- If an agent fails: Report the failure, continue with the other agent's results
- If commit fails (pre-commit hook): Report the error, do NOT retry with `--no-verify`
