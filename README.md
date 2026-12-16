# agent-skills

Personal agent skills, managed with [Vercel's `skills` CLI](https://github.com/vercel-labs/skills) so they install the same way across every agent harness (Claude Code, ZCode, OpenCode, amp, and more) instead of being locked to one tool's plugin format.

## Layout

Skills live under `skills/<category>/<name>/SKILL.md`:

- `github/` — GitHub PR workflow: fetching changes, fetching/replying to review comments, requesting reviewers
- `domain-docs/` — what a project knows that its code can't say: decisions and their reasons (ADRs), and the words it uses for its own concepts

Each skill is a directory containing a `SKILL.md` with YAML frontmatter (`name`, `description`) and its instructions in the body. A `.claude-plugin/plugin.json` at the repo root groups them under "Kaoths Skills" in `skills list`.

## Install

```bash
npx skills add kaoths/agent-skills
```

Pick the skills you want and which agents to install them to (`-g` for a global, cross-project install).

## Claude Code plugins

Everything under `skills/` is harness-agnostic. `plugins/` is the exception: it holds plugins that only
work in Claude Code, because they use Claude Code features other agents don't read (such as language
servers). `npx skills add` doesn't install them.

The repo doubles as a Claude Code plugin marketplace named `kaoths` (`.claude-plugin/marketplace.json`):

```bash
claude plugin marketplace add kaoths/agent-skills
claude plugin install <plugin>@kaoths
```

| Plugin | What it does |
| --- | --- |
| [ts-native-lsp](./plugins/ts-native-lsp/README.md) | TypeScript/JavaScript code intelligence through TypeScript 7's built-in language server (`tsc --lsp`), for when the official `typescript-lsp` plugin can't find `tsserver.js` |
| `kaoths-skills` | The skills above as one Claude Code plugin, an alternative to `npx skills add` for Claude Code users |

## Reference

### GitHub

- **[fetch-pr-detail](./skills/github/fetch-pr-detail/SKILL.md)** — Fetch a PR's metadata and file changes via a two-phase hybrid approach: triage file stats first (no patches), then pull full diffs only for files worth looking at. Skips lockfiles, codegen, and trivial wiring changes by default.
- **[fetch-pr-review-comments](./skills/github/fetch-pr-review-comments/SKILL.md)** — Fetch a PR's inline review comments and general issue-style comments via `gh api`.
- **[reply-pr-review-comments](./skills/github/reply-pr-review-comments/SKILL.md)** — Reply to a specific inline review comment, threaded, with an `[AgentName::ModelName]` signature so reviewers can tell AI-authored replies apart from human ones. User-invoke only.
- **[request-pr-reviewers](./skills/github/request-pr-reviewers/SKILL.md)** — Request PR reviewers (including Copilot) by browsing valid candidates and confirming a selection conversationally, instead of requiring an exact login upfront. User-invoke only.

### Domain docs

- **[writing-adrs](./skills/domain-docs/writing-adrs/SKILL.md)** — Record what was decided and why, never how. Amends an existing ADR before writing a new one, names files by subject with no numbers, and turns a finished plan's decisions into ADRs instead of committing the plan.
- **[defining-domain-terms](./skills/domain-docs/defining-domain-terms/SKILL.md)** — Settle one word per concept and record it in `DOMAIN-TERMS.md` (root for shared terms, per service for its own). Steps in when a word is about to stick in code, an API, UI text, docs or an ADR.
