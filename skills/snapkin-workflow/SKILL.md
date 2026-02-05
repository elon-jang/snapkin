---
name: snapkin-workflow
description: This skill should be used when the user asks to "정리해줘", "세션 마무리", "session wrap up", "update docs", "문서 정리", "레슨 기록", "교훈 남겨", "이거 기억해둬", "snapkin", "napkin", "프로젝트 초기화", "docs sync", "세션 종료"
version: 1.0.0
---

# Snapkin Workflow

Multi-Agent Session Management Protocol. Routes user intent to the appropriate command.

## Intent Routing

Analyze the user's request and route to the correct command:

| Intent | Route To | Examples |
|--------|----------|----------|
| Full session wrap-up | `/snapkin:snapkin` | "정리해줘", "세션 마무리", "session wrap up", "docs sync", "세션 종료" |
| Project initialization | `/snapkin:snapkin-init` | "프로젝트 초기화", "snapkin init", "napkin stack 만들어" |
| Quick lesson | `/snapkin:snapkin-lesson` | "레슨 기록", "교훈 남겨", "이거 기억해둬" |
| Plan update (removed) | — | "계획 변경", "플랜 업데이트" → 제거됨. `[Future]` 태그로 `/snapkin:snapkin-lesson`에 기록하세요. |

## The Napkin Stack

2 project documents managed by 2 specialized agents:

```
┌─────────────────────────────────────────┐
│              Napkin Stack                │
├──────────┬──────────────────────────────┤
│ historian│          auditor             │
│          │                              │
│ LESSONS  │ CLAUDE.md                    │
│  .md     │ (conventions + session ctx)  │
└──────────┴──────────────────────────────┘
```

## Full Session Workflow (/snapkin:snapkin)

```
┌─────────────────────────────────────────────────────────┐
│  Phase 1: Dispatch                                      │
│  git diff + read existing docs + build session summary  │
├─────────────────────────────────────────────────────────┤
│  Phase 2: Parallel Scribble                             │
│  ┌───────────┐  ┌──────────────────────────────┐        │
│  │ historian  │  │           auditor            │        │
│  │ LESSONS.md │  │ CLAUDE.md (conventions +     │        │
│  │            │  │   session context)           │        │
│  └───────────┘  └──────────────────────────────┘        │
├─────────────────────────────────────────────────────────┤
│  Phase 3: Synthesize & Validate                         │
│  Security scan + session context check + dedup          │
├─────────────────────────────────────────────────────────┤
│  Phase 4: Snap-Commit                                   │
│  git add 2 files + commit                               │
└─────────────────────────────────────────────────────────┘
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

## Quick Reference

| When | Use |
|------|-----|
| End of session | `/snapkin:snapkin` |
| New project | `/snapkin:snapkin-init` |
| Learn something | `/snapkin:snapkin-lesson [tag] text` |

<!-- e2e test trigger: cache fix verification -->
<!-- baseline detection test B -->
