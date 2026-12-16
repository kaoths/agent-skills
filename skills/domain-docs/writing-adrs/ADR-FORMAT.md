# ADR shapes

## New

```md
---
status: proposed              # proposed → accepted → superseded by <path>[, <path>]
date: YYYY-MM-DD
affects:                      # paths this decision constrains; grep finds the ADR through these
  - src/module/
related:                      # optional
  - "docs/adr/other-subject.md — one line on why it matters here"
---

# <the decision, as a sentence>

<What forced a choice, what was chosen, and why. One paragraph is usually enough.>
```

Add only if they earn their place:

- `## Rejected` — alternatives someone would otherwise suggest again, each with the reason it lost.
- `## Costs` — what this decision makes harder, when it isn't obvious.

## Amended

```md
---
status: accepted
date: YYYY-MM-DD              # when first decided
amended: YYYY-MM-DD           # latest amendment
affects:
  - src/module/
  - src/other/                # widened by an amendment
---

# <the decision as it stands today>

## Current rule

<Today's rule, complete on its own. Rewritten with every amendment. Readers who only need the rule stop here.>

## Original decision

<Original text, untouched except that its own headings drop one level: ### Rejected, ### Costs.>

## Amendments

### YYYY-MM-DD — <the change in a few words>

<What changed and why. Name what was rejected, if anything.>
```

## Rules of thumb

- Every path is repo-relative: `affects:`, `related:`, `superseded by`, and references from code.
- `affects:` lists folders for broad decisions and files for narrow ones. Keep it current: it is how code finds its ADRs.
- A `related:` entry is a quoted string, `"<path> — <reason>"`. The quotes keep it valid YAML whatever the reason contains.
- `superseded by` points at the replacing ADR's path, or lists each path, comma-separated, when a decision was split.
