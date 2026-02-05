# Snapkin Insights

Analyze LESSONS.md to extract insights, identify patterns, and generate retrospectives from accumulated session learnings.

## Mode Selection

Parse the command arguments:

| Invocation | Mode | Description |
|------------|------|-------------|
| `/snapkin insights` | Summary | 전체 통계, 카테고리 분포, 반복 키워드, 주요 패턴 |
| `/snapkin insights errors` | Category | [Error-Fix] 항목만 필터 |
| `/snapkin insights decisions` | Category | [Decision] 항목만 필터 |
| `/snapkin insights insights` | Category | [Insight] 항목만 필터 |
| `/snapkin insights future` | Category | [Future] 항목만 (자동화 후보) |
| `/snapkin insights domain` | Category | [Domain] 항목만 필터 |
| `/snapkin insights prompt` | Category | [Prompt] 항목만 필터 |
| `/snapkin insights search <keyword>` | Search | 키워드 검색 |
| `/snapkin insights weekly` | Period | 최근 7일 회고 |
| `/snapkin insights monthly` | Period | 최근 30일 회고 |

---

## Step 1: Validate LESSONS.md Exists

Read `LESSONS.md` from the project root.

- **File not found**: Display message and suggest `/snapkin init`:
  ```markdown
  ## LESSONS.md Not Found

  No LESSONS.md file exists in this project.
  Run `/snapkin init` to initialize the Napkin Stack.
  ```

- **File empty or no lessons**: Display message:
  ```markdown
  ## No Lessons Found

  LESSONS.md exists but contains no lesson entries yet.
  Use `/snapkin` to sync your session or `/snapkin lesson` to add individual lessons.
  ```

---

## Step 2: Parse Content

Extract the following from LESSONS.md:

1. **Date sections**: Lines starting with `## YYYY-MM-DD`
2. **Lesson entries**: Lines starting with `- **[Category]**`
3. **Categories**: Extract tags from `[Error-Fix]`, `[Decision]`, `[Insight]`, `[Domain]`, `[Prompt]`, `[Future]`

---

## Mode: Summary (기본)

When no arguments or unrecognized arguments are provided.

### Output Format

```markdown
## LESSONS.md 인사이트

### 통계
- 총 항목: {total_count}개
- 기간: {oldest_date} ~ {newest_date}
- 일수: {days_span}일

### 카테고리 분포

| 카테고리 | 개수 | 비율 |
|----------|------|------|
| [Decision] | {n} | {%}% |
| [Insight] | {n} | {%}% |
| [Error-Fix] | {n} | {%}% |
| [Domain] | {n} | {%}% |
| [Future] | {n} | {%}% |
| [Prompt] | {n} | {%}% |

### 반복 키워드 (3회 이상)

Extract meaningful keywords from lesson text (ignore common words like "the", "a", "is", etc.):

- {keyword} ({count}회) — {brief context}
- ...

### 주요 실수 패턴 ([Error-Fix])

List all [Error-Fix] entries, newest first:

1. {error description}
2. ...

(If none: "실수 패턴이 기록되지 않았습니다.")

### 자동화 후보 ([Future])

List all [Future] entries:

1. {future idea}
2. ...

(If none: "자동화 후보가 기록되지 않았습니다.")

### 주요 인사이트 ([Insight])

List up to 5 most recent [Insight] entries:

1. {insight}
2. ...

(If none: "인사이트가 기록되지 않았습니다.")
```

---

## Mode: Category Filter

When argument is one of: `errors`, `decisions`, `insights`, `future`, `domain`, `prompt`

Map argument to category tag:
- `errors` → `[Error-Fix]`
- `decisions` → `[Decision]`
- `insights` → `[Insight]`
- `future` → `[Future]`
- `domain` → `[Domain]`
- `prompt` → `[Prompt]`

### Output Format

```markdown
## [{Category}] 항목 ({count}개)

### {date1}

- {lesson entry without the category tag prefix}
- ...

### {date2}

- {lesson entry}
- ...

(Continue for all dates with matching entries)
```

If no matches found:
```markdown
## [{Category}] 항목 (0개)

해당 카테고리의 항목이 없습니다.
```

---

## Mode: Search

When argument starts with `search` followed by a keyword.

### Output Format

```markdown
## "{keyword}" 검색 결과 ({count}개)

1. **[{Category}]** ({date}) {lesson text}
2. **[{Category}]** ({date}) {lesson text}
...
```

If no matches found:
```markdown
## "{keyword}" 검색 결과 (0개)

"{keyword}"와 일치하는 항목이 없습니다.
```

---

## Mode: Period Retrospective

When argument is `weekly` or `monthly`.

Calculate date range:
- `weekly`: Last 7 days from today
- `monthly`: Last 30 days from today

### Output Format

```markdown
## {Period} 회고 ({start_date} ~ {end_date})

### 이번 {period} 학습

- 새 항목: {count}개
- 카테고리: {category1} {n1}, {category2} {n2}, ...

### 날짜별 활동

| 날짜 | 항목 수 | 주요 카테고리 |
|------|---------|---------------|
| {date} | {n} | {top_category} |
| ... | ... | ... |

### 반복 주제

Identify topics that appear 2+ times in the period:

⚠️ "{topic}" 관련 항목이 {n}회 → {interpretation}

(If no repeated topics: "반복되는 주제가 없습니다.")

### 실수 패턴

List [Error-Fix] entries from the period:

- {error description}

(If none: "이 기간 동안 기록된 실수가 없습니다.")

### 자동화 기회

List [Future] entries from the period:

- {future idea}

(If none: "이 기간 동안 기록된 자동화 후보가 없습니다.")

### 다음 {period} 주의사항

Based on patterns observed, suggest 2-3 actionable items:

- {actionable suggestion based on error patterns}
- {actionable suggestion based on repeated topics}
```

---

## Implementation Notes

### Counting Categories

Use Grep to count occurrences:
```
Grep pattern="\[Error-Fix\]" path=LESSONS.md output_mode=count
Grep pattern="\[Decision\]" path=LESSONS.md output_mode=count
...
```

### Extracting Dates

Use Grep to find date headers:
```
Grep pattern="^## [0-9]{4}-[0-9]{2}-[0-9]{2}" path=LESSONS.md output_mode=content
```

### Keyword Frequency

Read the file and analyze word frequency, filtering out:
- Common English words (the, a, is, are, was, were, to, for, in, on, at, etc.)
- Common Korean particles (은, 는, 이, 가, 을, 를, 에, 의, etc.)
- Category tags themselves
- Single-character words
- Numbers

### Date Range Filtering

For weekly/monthly modes, calculate target dates and filter entries:
```bash
# Get today's date
date +%Y-%m-%d

# Calculate start date (7 days ago for weekly, 30 for monthly)
date -v-7d +%Y-%m-%d  # macOS
```

---

## Error Handling

| Scenario | Response |
|----------|----------|
| LESSONS.md not found | Suggest `/snapkin init` |
| Empty LESSONS.md | Suggest `/snapkin` or `/snapkin lesson` |
| No matches for search | "No matches for '{keyword}'" |
| No entries in period | "No lessons recorded in this period" |
| Invalid argument | Fall back to Summary mode |
