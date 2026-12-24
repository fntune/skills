# fntune/skills

> Claude Code plugin marketplace — specialized agents, slash commands, and workflow automation for developers.

```bash
# Claude Code
claude plugin marketplace add fntune/skills
claude plugin install ts-strict@fntune-skills

# Any agent (Claude Code, Codex CLI, Gemini CLI, ...)
npx skills add fntune/skills
```

Six focused plugins. Install only what you need.

---

## Plugins

### ts-strict — TypeScript strict mode migration

Migrates an existing project to `strict: true`. It corrects shared types and boundary validation first, and then enables the flags.

**What it does:**
- Records a baseline with your own compiler, configuration and scripts
- Groups errors by cause: untyped responses, weak query results, optional state, callback contracts, index access
- Corrects the shared producer before the callers, with your existing schema tools
- Enables strict flags in dependency order, without `as any`, disabled rules or loosened tests

Biome, Drizzle and Zod guidance applies only when your project uses those tools.

**Run it:** `/ts-strict`. It does not start by itself.

---

### swarm-audit — Multi-agent codebase review and fix

Discovers issues from the codebase itself, triages them, then fixes — all with parallel agents. You don't define the rules; the agents find the problems.

**Pipeline:**
1. **Review** — partitions codebase into domains, spawns parallel reviewer agents per domain
2. **Triage** — team lead deduplicates and prioritizes findings
3. **Test** — optionally checks UI pages after changes (browser-tester agent)
4. **Fix** — parallel worker subagents fix issues, one for each domain
5. **Verify** — type-check, lint, tests

**Use for:** security sweeps, type safety audits, code quality passes, pre-release reviews

**Run it:** `/swarm-audit [scope] [--skip-browser] [--review-only]`. It does not start by itself.

---

### orchestrate — Staged plan executor

Takes an approved plan with several stages, finds what is already complete, and implements the rest in dependency order.

**What it does:**
- Classifies each stage as complete, partial or not started from the code, not from old status labels
- Runs independent stages in parallel with separate file ownership, and serializes stages that share files
- Uses the checks that your workspace configures, and keeps their failures visible
- Records the verification evidence and the remaining blockers in the plan

**Use for:** large refactors with an existing plan, phased migrations, work across several pull requests

**Run it:** `/orchestrate <path-to-plan>`. It does not start by itself.

---

### design-exploration — Design variants of a page

Creates distinct visual variants of an existing page, so that you can compare design directions. It makes two variants when you do not give a count.

**What it does:**
- Keeps the copy, behavior, accessibility and navigation of the source page
- Uses your framework, components and fonts, and does not replace the production route
- Gives you a simple way to compare the variants, and checks each one in a rendered page

**Run it:** `/design-exploration <source-page> [count]`. It does not start by itself.

---

### trace — Dependency tree mapper

Maps codebase dependencies from entry points to leaves. Outputs a dependency tree and a numbered reading order (leaves first, entry last). Uses only Grep, Glob, and Read — no model calls, instant results.

**Output:**
- Nested dependency tree from entry point to all leaves
- Numbered reading order for onboarding or refactoring planning

**Use for:** onboarding to a new codebase, understanding what to read before moving files

**Run it:** `/trace`. It does not start by itself.

---

### utils — Slash commands and subagents for everyday workflows

Nine slash commands and three subagents for common developer tasks.

**Slash commands:**

| Command | What it does |
|---------|-------------|
| `/ask` | Structured decision gathering with tradeoff analysis |
| `/commit-push` | Commit and push the current branch |
| `/debloat` | Remove AI slop and unnecessary code |
| `/dry` | Find DRY violations — duplicated logic, repeated patterns |
| `/lint` | Run pyright, ruff and pylint, then fix import order and known noise rules |
| `/triage` | Review issues against code, identify patterns, plan fixes |
| `/update-claude` | Update CLAUDE.md from conversation discoveries |
| `/web-interface-guidelines` | Check UI code against Vercel Web Interface Guidelines |
| `/worktree-diff` | Compare a file across all worktrees and consolidate changes |

**Subagents:**

| Agent | What it does |
|-------|-------------|
| `code-audit-reviewer` | Systematic code review against specs; catches AI-introduced issues, missing error handling, and inconsistencies |
| `quick-refactor` | Fast mechanical refactoring — renames, moves, reformats, import updates |
| `task-executor` | Precise execution of well-defined tasks without deviation or interpretation |

---

## Installation

### Claude Code (native plugin)

```bash
# Add the marketplace once
claude plugin marketplace add fntune/skills

# Install individual plugins
claude plugin install ts-strict@fntune-skills
claude plugin install utils@fntune-skills
claude plugin install swarm-audit@fntune-skills
claude plugin install design-exploration@fntune-skills
claude plugin install orchestrate@fntune-skills
claude plugin install trace@fntune-skills
```

### Cross-agent (skills.sh)

Works with Claude Code, Codex CLI, Gemini CLI, and [30+ other agents](https://skills.sh/):

```bash
# All skills
npx skills add fntune/skills

# Single skill
npx skills add fntune/skills@ts-strict
npx skills add fntune/skills@swarm-audit
```

---

## Plugin structure

```
<plugin>/
  .claude-plugin/plugin.json    manifest (name, version, description, triggers)
  skills/<name>/SKILL.md        contextual knowledge — loaded when relevant
  commands/<name>.md            slash commands — user-invokable actions
  agents/<name>.md              subagents — delegated task specialists
```

---

## License

MIT
