# CLAUDE.md — Snapkin

## Code Style

- Language: Markdown / Shell (Claude Code Plugin)
- Formatting: Standard Markdown

## Conventions

- Agent definitions go in `agents/` as `.md` files
- Commands go in `commands/` as `.md` files
- Skills go in `skills/` as subdirectories with templates
- Each agent has strict file ownership — no cross-writes
- `README.md` is read-only — not auto-written by any agent

## Important Rules

- Never commit secrets, API keys, or credentials
- Always run tests before committing
- Document variable names only, never actual values
- Session Context section in CLAUDE.md is fully rewritten each sync, not appended

## File Structure

```
snapkin/
├── README.md          # User-facing project documentation (read-only)
├── CLAUDE.md          # Code conventions + session context
├── LESSONS.md         # Session learnings, categorized insights
├── agents/
│   ├── auditor.md     # CLAUDE.md owner (conventions + session context)
│   └── historian.md   # LESSONS.md owner
├── commands/
│   ├── snapkin.md         # Full session wrap-up command
│   ├── snapkin-init.md    # Initialize Napkin Stack
│   └── snapkin-lesson.md  # Quick lesson entry
└── skills/
    └── snapkin-workflow/
        └── templates/     # Template files for init
```

## Dependencies

- Claude Code CLI
- Git (for snap-commit phase)

## Development

```bash
# Install
git clone https://github.com/elon-jang/snapkin.git

# Run
claude  # /snapkin:* commands auto-activate

# Test
# Manual testing via Claude Code CLI
```

<!-- SNAPKIN:SESSION_CONTEXT_START -->
## Session Context

> Current state snapshot. Fully rewritten each session sync by the auditor agent.

### Last Sync

- **Date**: 2026-02-05
- **Session**: Napkin Stack 5→3 reduction (5 files/3 agents → 2 files/2 agents)

### Active Work

- Reduced Napkin Stack from 5 documents to 2 (CLAUDE.md + LESSONS.md)
- Merged CONTEXT.md into CLAUDE.md Session Context section
- Removed PLAN.md, strategist agent, and snapkin-plan command
- README.md made read-only (not auto-written by agents)

### Blockers

No blockers.

### Next Entry Point

Architecture reduction complete. Next steps:
- Test `/snapkin:snapkin-init` in a fresh project to verify 2-file initialization
- Test `/snapkin:snapkin` to verify 2-agent parallel execution and Session Context rewrite
- Verify the auditor agent correctly finds and rewrites between SNAPKIN markers

### Recent Changes

- `agents/auditor.md` — Rewritten: owns only CLAUDE.md, handles both conventions and session context
- `agents/strategist.md` — Deleted
- `commands/snapkin.md` — Rewritten: 2 agents, 2 files, session context validation
- `commands/snapkin-init.md` — Rewritten: 2 files only
- `commands/snapkin-plan.md` — Deleted
- `skills/snapkin-workflow/SKILL.md` — Rewritten: 2 agents, 2 files, no plan routing
- `skills/snapkin-workflow/templates/CLAUDE.template.md` — Added Session Context section with markers
- `skills/snapkin-workflow/templates/PLAN.template.md` — Deleted
- `skills/snapkin-workflow/templates/CONTEXT.template.md` — Deleted
- `skills/snapkin-workflow/templates/README.template.md` — Deleted
- `.claude-plugin/plugin.json` — Updated description and keywords
- `.claude-plugin/marketplace.json` — Updated description and keywords
<!-- SNAPKIN:SESSION_CONTEXT_END -->
