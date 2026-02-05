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
- **Session**: P0/P1/P2 bug fixes and Session Context improvements

### Active Work

- Fixed subagent_type namespace bug (historian → historian.md, auditor → auditor.md)
- Changed git diff strategy from HEAD~1 to baseline detection (last snapkin sync commit)
- Added removed plan trigger handling guidance to workflow skill
- Implemented Session Context size guidelines (40 lines total, max 10 items per list)
- Added Key Files section to Session Context for critical file awareness
- Added Write tool to snapkin-lesson allowed tools

### Blockers

No blockers.

### Next Entry Point

Session improvement batch complete. Next steps:
- Investigate plugin cache issue (old command version still loading after edits)
- Test full `/snapkin:snapkin` workflow end-to-end to validate all fixes
- Verify git diff baseline detection works correctly in practice

### Recent Changes

- `commands/snapkin.md` — Fixed subagent_type bug, git diff baseline detection, Key Files validation
- `skills/snapkin-workflow/SKILL.md` — Fixed subagent_type names, added removed plan guidance
- `agents/auditor.md` — Added Key Files sub-section and Size Guidelines to Session Context
- `skills/snapkin-workflow/templates/CLAUDE.template.md` — Added Key Files section
- `CLAUDE.md` — Added Key Files section to Session Context
- `commands/snapkin-lesson.md` — Added Write to allowed-tools

### Key Files

```
commands/snapkin.md              — Orchestrates full session sync workflow
agents/auditor.md                — CLAUDE.md owner (conventions + session context)
agents/historian.md              — LESSONS.md owner
skills/snapkin-workflow/SKILL.md — Intent routing, workflow documentation
CLAUDE.md                        — Project conventions + session state
```
<!-- SNAPKIN:SESSION_CONTEXT_END -->
