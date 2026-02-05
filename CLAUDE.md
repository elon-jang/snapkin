# CLAUDE.md — Snapkin

## Code Style

- Language: Markdown / Shell (Claude Code Plugin)
- Formatting: Standard Markdown

## Conventions

- Agent definitions go in `agents/` as `.md` files
- Unified `/snapkin` skill in `skills/snapkin/` with subcommand routing
- Implementation files in `skills/snapkin/impl/` for each subcommand
- Each agent has strict file ownership — no cross-writes
- `README.md` is read-only — not auto-written by any agent

## Execution Modes

| Mode | Command | Behavior |
|------|---------|----------|
| **Full** | `/snapkin` | 4-phase workflow: dispatch → parallel agents → validator → commit |
| **Quick** | `/snapkin quick [msg]` | Session Context only, no agents, fast commit |
| **Review** | `/snapkin review` | Full workflow + user confirmation before commit |

See `skills/snapkin/impl/full.md` for detailed mode specifications.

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
├── docs/
│   └── comparison-session-wrap.md  # Architecture comparison with session-wrap
└── skills/
    └── snapkin/
        ├── SKILL.md        # Unified /snapkin command with subcommand routing
        ├── impl/
        │   ├── full.md     # Full session wrap-up (4-phase workflow)
        │   ├── init.md     # Initialize Napkin Stack
        │   ├── lesson.md   # Quick lesson entry
        │   └── insights.md # LESSONS.md analysis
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
claude  # /snapkin command auto-activates

# Test
# Manual testing via Claude Code CLI

# Clear plugin cache during development (requires new session to take effect)
rm -rf ~/.claude/plugins/cache/snapkin/
```

<!-- SNAPKIN:SESSION_CONTEXT_START -->
## Session Context

> Current state snapshot. Fully rewritten each session sync by the auditor agent.

### Last Sync

- **Date**: 2026-02-06
- **Session**: Command unification refactoring

### Active Work

Unified command architecture complete:
- Merged all `/snapkin-*` commands into single `/snapkin` with subcommand routing (`init`, `lesson`, `quick`, `review`)
- Migrated from `commands/` directory to `skills/snapkin/impl/` structure
- Fixed validator agent: model `sonnet` → `haiku` (cost optimization)
- Added Troubleshooting section to README.md

### Blockers

No blockers.

### Next Entry Point

- **[P1]** Test all subcommands — `/snapkin init`, `/snapkin lesson`, `/snapkin quick`, `/snapkin review`
- **[P2]** Clear cache and test in fresh session — `rm -rf ~/.claude/plugins/cache/snapkin/`
- **[P2]** Implement `/snapkin insights` — `skills/snapkin/impl/insights.md` (placeholder only)
- **[P3]** Monitor marketplace approval — v2.0.0 submitted

### Recent Changes

- `skills/snapkin/SKILL.md` + `impl/*.md` — NEW unified command architecture (4 impl files)
- Deleted `commands/` directory (3 files) and `skills/snapkin-workflow/`
- `README.md` — Command table updated, Troubleshooting added
- `agents/validator.md` — Model fix: sonnet → haiku

### Key Files

```
skills/snapkin/SKILL.md       — Unified router + subcommand dispatch
skills/snapkin/impl/full.md   — Full/Quick/Review modes
agents/auditor.md             — CLAUDE.md owner (this file)
agents/validator.md           — Haiku validator (fixed)
```
<!-- SNAPKIN:SESSION_CONTEXT_END -->
