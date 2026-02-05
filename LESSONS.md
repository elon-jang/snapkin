# LESSONS — Snapkin

> Session learnings and insights. Each entry is tagged with a category.

## Categories

| Tag | Meaning |
|-----|---------|
| `[Error-Fix]` | Bug encountered and how it was resolved |
| `[Decision]` | Architectural or design choice made |
| `[Insight]` | Non-obvious discovery about the codebase |
| `[Domain]` | Domain-specific knowledge learned |
| `[Prompt]` | Effective prompting patterns discovered |
| `[Future]` | Ideas or improvements to revisit later |

---

## 2026-02-05

- **[Decision]** Reduced Napkin Stack from 5 files to 2 core files (CLAUDE.md, LESSONS.md) — removed PLAN.md, CONTEXT.md, and README.template.md from agent ownership to simplify maintenance burden and reduce agent confusion.
- **[Decision]** Session context embedded in CLAUDE.md using HTML comment markers (SNAPKIN:SESSION_CONTEXT_START/END) instead of separate CONTEXT.md file — keeps temporal state co-located with rules while remaining invisible in rendered Markdown.
- **[Decision]** Made README.md read-only (user-controlled, not agent-written) — prevents agents from overwriting user documentation and establishes clear ownership boundary.
- **[Decision]** Removed Strategist agent entirely, consolidated responsibilities to Auditor and Historian — reduces from 3 agents to 2, simplifying the workflow and reducing coordination overhead.
- **[Decision]** Deleted snapkin-plan command along with PLAN.md — explicit plan tracking removed in favor of lightweight session-based workflow.
- **[Insight]** Agent file ownership is a critical boundary — strict write permissions (Auditor owns CLAUDE.md, Historian owns LESSONS.md) prevent conflicts and make the system more predictable.
- **[Insight]** Fewer files in the Napkin Stack reduces cognitive load for both agents and users — simpler mental model with just two auto-maintained files (CLAUDE.md, LESSONS.md).
