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

## Execution Modes

| Mode | Command | Behavior |
|------|---------|----------|
| **Full** | `/snapkin` | 4-phase workflow: dispatch → parallel agents → validator → commit |
| **Quick** | `/snapkin quick [msg]` | Session Context only, no agents, fast commit |
| **Review** | `/snapkin review` | Full workflow + user confirmation before commit |

See `commands/snapkin.md` for detailed mode specifications.

## Agent Architecture

| Agent | Owns | Model | Responsibility |
|-------|------|-------|----------------|
| **historian** | LESSONS.md | Sonnet | Extract lessons, categorize, detect automation candidates |
| **auditor** | CLAUDE.md | Sonnet | Update conventions, rewrite Session Context with P0-P3 priorities |
| **validator** | (read-only) | Haiku | Security scan, structure validation, duplicate detection, size limits |

## Important Rules

- Never commit secrets, API keys, or credentials
- Always run tests before committing
- Document variable names only, never actual values
- Session Context section in CLAUDE.md is fully rewritten each sync, not appended
- Plugin cache at `~/.claude/plugins/cache/snapkin/` must be cleared manually during development
- Cache clear only takes effect in new sessions (skill list loaded at session start)
- Next Entry Point uses P0-P3 priority tags: P0 (blocking), P1 (critical), P2 (important), P3 (nice-to-have)
- At least 1 Next Entry Point required, max 5 entries, highest priority first

## File Structure

```
snapkin/
├── .claude-plugin/
│   ├── plugin.json         # Claude Code plugin metadata
│   └── marketplace.json    # Marketplace submission metadata
├── .gitignore              # Git ignore patterns
├── README.md               # User-facing project documentation (read-only)
├── CLAUDE.md               # Code conventions + session context
├── LESSONS.md              # Session learnings, categorized insights
├── agents/
│   ├── auditor.md          # CLAUDE.md owner (conventions + session context)
│   ├── historian.md        # LESSONS.md owner
│   └── validator.md        # Read-only validator (Phase 3)
├── commands/
│   ├── snapkin.md          # Full session wrap-up command
│   ├── snapkin-init.md     # Initialize Napkin Stack
│   └── snapkin-lesson.md   # Quick lesson entry
├── docs/
│   └── comparison-session-wrap.md  # Architecture comparison with session-wrap
└── skills/
    └── snapkin-workflow/
        ├── SKILL.md        # Intent routing, workflow documentation
        └── templates/
            ├── CLAUDE.template.md   # Template for CLAUDE.md initialization
            └── LESSONS.template.md  # Template for LESSONS.md initialization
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

# Clear plugin cache during development (requires new session to take effect)
rm -rf ~/.claude/plugins/cache/snapkin/
```

<!-- SNAPKIN:SESSION_CONTEXT_START -->
## Session Context

> Current state snapshot. Fully rewritten each session sync by the auditor agent.

### Last Sync

- **Date**: 2026-02-05
- **Session**: Initial git commit and plugin cache investigation

### Active Work

- Committed all 12 untracked plugin source files to git (agents, commands, skills, plugin metadata, README, .gitignore)
- Investigated plugin cache issue — old command version loading despite edits
- Cleared plugin cache at `~/.claude/plugins/cache/snapkin/` to resolve stale loading
- Added e2e test trigger comment to SKILL.md to verify cache fix and baseline detection
- Confirmed cache clear only takes effect in new sessions (skill list loaded at session start)

### Blockers

No blockers.

### Next Entry Point

All source files now in git. Cache clear process documented. Next steps:
- Start new session to verify cache clear took effect
- Test full `/snapkin:snapkin` workflow end-to-end with fresh cache
- Verify git diff baseline detection works correctly (should show commits a10765c and 41bcd04)

### Recent Changes

- All 12 plugin source files — Initial commit (agents, commands, skills, plugin metadata, docs)
- `skills/snapkin-workflow/SKILL.md` — Added e2e test trigger comment
- `CLAUDE.md` — Updated File Structure with .claude-plugin/ and templates, added cache clear instructions

### Key Files

```
commands/snapkin.md              — Orchestrates full session sync workflow
agents/auditor.md                — CLAUDE.md owner (conventions + session context)
agents/historian.md              — LESSONS.md owner
skills/snapkin-workflow/SKILL.md — Intent routing, workflow documentation
CLAUDE.md                        — Project conventions + session state
.claude-plugin/plugin.json       — Plugin metadata for Claude Code CLI
```
<!-- SNAPKIN:SESSION_CONTEXT_END -->
