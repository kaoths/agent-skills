---
name: writing-adrs
description: Write, amend or look up architecture decision records (ADRs), in docs/adr/ unless the repo keeps them elsewhere. Use when a decision is costly to undo and a reader of the code would not guess its reason; when planned work is landing and its decisions need recording instead of the plan being committed; or when asked about an ADR.
---

# Writing ADRs

An ADR keeps one thing the code cannot: **why it is the way it is.** It states what was decided and the reason. It never says how it is built. The code already says how, and a second copy only goes stale.

The repo and the user come first. If the repo already keeps ADRs (anywhere, in any format), has written ADR rules (a README in an ADR folder, CLAUDE.md, AGENTS.md), or the user asks for something different, follow that where it differs from this skill. If the repo has a `DOMAIN-TERMS.md` or another glossary, use its words.

## 1. Does this need an ADR?

Write one only if all three are true:

- **Undoing it is expensive.** Reverting would take real work, a migration, or a customer conversation.
- **The code alone misleads.** Without the reason, a careful engineer would "fix" it.
- **Something else was on the table.** There was a real alternative, and it lost for a reason worth keeping.

Good fits: how services talk to each other, who owns which data, lock-in choices, deliberate departures from the usual way, limits the code can't show (a law, a partner contract, a cost ceiling), and an option that was turned down and would otherwise be proposed again.

Not ADRs: bugs (fix or file them), how-tos, task lists, plans.

In a repo with no ADRs yet, offer to start them only when a decision passes this test, and only once per session. Don't create an ADR folder unasked.

## 2. Plans are scaffolding

A plan, spec or handoff is useful until the work lands, then it is wrong in small ways forever. Don't commit one, whichever tool produced it, unless the repo already tracks such files or the user says plans are kept. If the repo doesn't ignore it, leave it untracked; never delete it.

An ADR describes what is true, so it changes only in the change that makes it true:

- While planning, keep new or amended ADR text in the plan. A new ADR may already be drafted as a `status: proposed` file, left uncommitted unless the user wants proposals reviewed. Don't touch an accepted ADR yet: it would contradict the code that is still running.
- As the work lands, ask: *which of these choices pass step 1?* Write or amend those ADRs in the same change as the code, and mark new ones `accepted`. Commit only the way the user or the repo normally has you commit.
- If the work is dropped, delete its `proposed` ADR drafts (not the plan), unless the rejection itself is worth remembering (then it is an ADR about what was rejected).

## 3. Find what already exists

Look before writing. By default, ADRs live in `docs/adr/`:

- at the repo root, for most repos and for decisions that cross parts of a repo;
- inside one part (a service, package or app in a monorepo), for decisions that stay within it.

Repos that started earlier may keep them elsewhere (`doc/adr/`, `docs/decisions/`, `adr/`) or under other names. If they exist anywhere, use their location, naming and format instead of starting a second set.

Two ways in, and amending first needs both:

- **By subject:** list the ADR folders and read the titles. This is how you find the ADR to amend, and the only way in repos whose ADRs have no `affects:`.
- **By code:** to find the ADRs that constrain a piece of code, grep every ADR folder's `affects:` lists for the file's path **and each of its parent folders**: `affects:` often names a folder.

An ADR is a constraint unless it is `proposed` or superseded (or the repo's equivalent, such as draft, rejected or deprecated); an ADR with no status counts. A superseded one is history: never amend it; amend its successor.

## 4. Amend, or write a new one

**Amend by default.** A new file needs an obvious benefit, because every extra file on a subject is one more thing a reader, human or agent, must load to learn what is true today. When unsure, amend.

| Situation | Do |
|---|---|
| Refines, extends, partly changes or reverses a subject an ADR covers | Amend it. A reversal rewrites `Current rule` and logs the reversal in `Amendments`. If several ADRs are touched, amend each |
| A subject no ADR covers | New ADR |
| Overlaps an existing ADR, but opens a scope that clearly deserves its own page | New ADR, linked both ways in `related:`, each with a one-line reason |
| A different subject replaces an old one entirely (absorbed into a broader decision, or split apart) | New ADR(s); set the old one to `superseded by <path>`, listing every successor if it was split |

If the repo treats ADRs as immutable (never edited once accepted), follow it: write a new ADR and supersede the old one instead of amending.

## 5. Name the file after the subject

`<subject>.md` in kebab-case. No number: dates live in the frontmatter, and with several ADR folders numbers would be ambiguous anyway. In a repo that already numbers its ADRs, keep its scheme.

Name the topic, not the verdict: `payment-retries.md`, not `never-retry-declined-payments.md`. Amendments, reversals included, can change the verdict; the subject stays. Once created, a file is never renamed, because code and other ADRs point at its path. The title inside can change freely.

## 6. Write it short

Most ADRs are a title and one paragraph. Add sections only when they carry something. Shapes for a new and an amended ADR: [ADR-FORMAT.md](./ADR-FORMAT.md).

When amending:

1. The first time, add `## Current rule` under the title (today's rule, readable on its own), and move everything that was there before, `Rejected` and `Costs` included, under `## Original decision`, demoting their headings one level (`###`). That is the only edit the original text ever gets. Rewrite `Current rule` on every later amendment.
2. Append a dated entry under `## Amendments`: what changed, and why.
3. Update `amended:`, `affects:`, and the title if the verdict changed.
4. Leave the original text alone. It is the record of how the decision started.

## 7. Point to it, don't repeat it

All paths are repo-relative, everywhere: in code, in `affects:`, `related:` and `superseded by`.

- In code: one short comment with the path, e.g. `// stops at 3 on purpose: billing/docs/adr/payment-retries.md`. The reasoning lives in the ADR.
- Between ADRs: `related:` entries with the path and why the other one matters.
