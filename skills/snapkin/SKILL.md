---
name: snapkin
description: Multi-Agent Session Management - unified command for session wrap, init, lesson, insights
argument-hint: "[init|lesson|insights|quick|review] [args...]"
version: 2.0.0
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

# Snapkin

Multi-Agent Session Management Protocol. Single unified command for all Snapkin operations.

## Argument Parsing

Parse the first argument to determine the subcommand:

| Command | Subcommand | Action |
|---------|------------|--------|
| `/snapkin` | (none) | Full session wrap-up (4-phase workflow) |
| `/snapkin quick [msg]` | `quick` | Quick sync - Session Context only |
| `/snapkin review` | `review` | Full wrap-up with user confirmation |
| `/snapkin init` | `init` | Initialize Napkin Stack documents |
| `/snapkin lesson [tag] <text>` | `lesson` | Add single lesson entry |
| `/snapkin insights [mode]` | `insights` | Analyze LESSONS.md |

### Routing Logic

1. Extract the first word after `/snapkin` as the subcommand
2. Route based on subcommand:
   - `init` → Read and execute `skills/snapkin/impl/init.md`
   - `lesson` → Read and execute `skills/snapkin/impl/lesson.md` (pass remaining args)
   - `insights` → Read and execute `skills/snapkin/impl/insights.md` (pass remaining args)
   - `quick` → Read `skills/snapkin/impl/full.md` and execute Quick Mode workflow
   - `review` → Read `skills/snapkin/impl/full.md` and execute Review Mode workflow
   - (none/other) → Read `skills/snapkin/impl/full.md` and execute Full Mode workflow

### Implementation File Resolution

Find implementation files in this order:
1. Current working directory: `./skills/snapkin/impl/`
2. Plugin cache: `~/.claude/plugins/cache/snapkin/snapkin/*/skills/snapkin/impl/`

**IMPORTANT**: Read the appropriate impl file and follow its instructions completely.

---

## Quick Reference

| When | Use |
|------|-----|
| End of session | `/snapkin` |
| Quick sync (no lessons) | `/snapkin quick` or `/snapkin quick "message"` |
| Review before commit | `/snapkin review` |
| New project | `/snapkin init` |
| Learn something | `/snapkin lesson [tag] text` |
| Analyze lessons | `/snapkin insights [mode]` |

---

## The Napkin Stack

2 project documents managed by 3 specialized agents:

```
┌─────────────────────────────────────────┐
│              Napkin Stack                │
├──────────┬──────────────────────────────┤
│ historian│          auditor             │
│          │                              │
│ LESSONS  │ CLAUDE.md                    │
│  .md     │ (conventions + session ctx)  │
├──────────┴──────────────────────────────┤
│ validator (read-only)                   │
│ Security + Structure + Dedup + Size     │
└─────────────────────────────────────────┘
```

---

## Workflow Overview

```
┌─────────────────────────────────────────────────────────┐
│  Mode Selection: /snapkin | /snapkin quick | /snapkin review │
├─────────────────────┬───────────────────────────────────┤
│  QUICK MODE         │  FULL MODE (default) / REVIEW     │
├─────────────────────┼───────────────────────────────────┤
│ P1: git diff        │ P1: git diff + docs + summary     │
│     CLAUDE.md only  │                                   │
├─────────────────────┼───────────────────────────────────┤
│ P2: SKIP            │ P2: Parallel Scribble             │
│                     │ ┌──────────┐  ┌──────────┐        │
│                     │ │historian │  │ auditor  │        │
│                     │ │LESSONS.md│  │CLAUDE.md │        │
│                     │ └──────────┘  └──────────┘        │
├─────────────────────┼───────────────────────────────────┤
│ P3: Direct update   │ P3: Validator (read-only)         │
│     Session Context │ Security+Structure+Dedup+Size     │
├─────────────────────┼───────────────────────────────────┤
│                     │ P3.5: User Review (review only)   │
│                     │ AskUserQuestion → commit/view/skip│
├─────────────────────┼───────────────────────────────────┤
│ P4: Quick Commit    │ P4: Snap-Commit                   │
│ git add CLAUDE.md   │ git add CLAUDE.md LESSONS.md      │
└─────────────────────┴───────────────────────────────────┘
```

### Phase 2: Agent Invocation

Launch both agents in a **single message** for true parallel execution:

```
Task(
    subagent_type="snapkin:historian",
    model="sonnet",
    description="Extract session lessons",
    prompt="[git diff + session summary + current LESSONS.md]"
)

Task(
    subagent_type="snapkin:auditor",
    model="sonnet",
    description="Audit conventions and session context",
    prompt="[git diff + session summary + current CLAUDE.md]"
)
```

### Phase 3: Validation (Main Agent)

After both agents complete, the orchestrator performs:

1. **Security scan**: Grep for API keys, passwords, tokens, secrets, .env values
2. **Session Context structure**: Verify SNAPKIN markers and required sub-sections exist
3. **Dedup check**: Ensure no duplicate entries across files
4. **Fix any issues** found before committing

### Phase 4: Commit

```bash
git add CLAUDE.md LESSONS.md
git commit -m "docs: snapkin session sync (YYYY-MM-DD) - [Summary]"
```
