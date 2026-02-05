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
- **Session**: Blog post completion and marketplace submission

### Active Work

- Completed 1225-line blog post comparing session-wrap vs Snapkin architecture and philosophy
- Bumped plugin version to 2.0.0 in both plugin.json and marketplace.json
- Published GitHub repository at elon-jang/snapkin (standalone plugin)
- Registered with claude-kit marketplace (elon-jang/claude-plugins)

### Blockers

No blockers.

### Next Entry Point

- **[P1]** Test review mode end-to-end — verify user confirmation step before commit — `/snapkin review`
- **[P2]** Install Snapkin in different environment to validate setup flow — test on fresh machine or clone
- **[P3]** Share blog post after marketplace approval — `docs/blog-wrap-vs-snapkin.md`

### Recent Changes

- `docs/blog-wrap-vs-snapkin.md` — NEW 1225-line comparison blog post (Korean)
- `.claude-plugin/plugin.json` — Version bumped to 2.0.0
- `.claude-plugin/marketplace.json` — Version bumped to 2.0.0

### Key Files

```
docs/blog-wrap-vs-snapkin.md     — Philosophy comparison (session-wrap vs Snapkin)
commands/snapkin.md              — Mode dispatch + 4-phase orchestration
agents/auditor.md                — CLAUDE.md owner with P0-P3 priorities
agents/historian.md              — LESSONS.md owner with deep extraction
.claude-plugin/marketplace.json  — Marketplace metadata v2.0.0
```
<!-- SNAPKIN:SESSION_CONTEXT_END -->
