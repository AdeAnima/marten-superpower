# marten-superpower

Personal feature-development workflow chain for Martin Westphal. Extends the
upstream [`superpowers`](https://github.com/obra/superpowers) plugin with two
mandatory new phases: **research** and **review**, each backed by parallel
subagents.

## What it does

Provides a single orchestrator skill (`marten-workflow`) that chains seven
phases for any non-trivial feature, refactor, or idea exploration:

1. **Brainstorm** — `superpowers:brainstorming`
2. **Research** — `marten-superpower:research-phase` *(new)*
3. **Plan** — `superpowers:writing-plans`
4. **Worktree** — `superpowers:using-git-worktrees`
5. **Execute** — `superpowers:executing-plans`
6. **Review** — `marten-superpower:review-phase` *(new)*
7. **Finish** — `superpowers:finishing-a-development-branch`

The two new phases enforce Martin's global rules:

- **Research phase**: dispatches ≥2 parallel subagents per topic, web +
  codebase, Chrome MCP banned, produces `research-report.md`.
- **Review phase**: runs `codex:adversarial-review` plus parallel
  `code-reviewer` and `security-review` subagents, fixes in-scope blockers,
  logs out-of-scope findings to `KNOWN_ISSUES.md`.

## Requirements

- [`superpowers`](https://github.com/obra/superpowers) plugin installed (this
  plugin invokes its skills)
- `codex` plugin installed and `codex-companion.mjs` allow-listed in
  `.claude/settings.local.json`
- Built-in `code-reviewer` and `security-review` agents/skills available

## Installation

```bash
# Local install for development
cc --plugin-dir /Users/marten/Code/agents/marten-superpower
```

Or symlink/copy into your plugins directory.

## Usage

The orchestrator skill auto-triggers on phrases like:

- "Let's build / add / implement X"
- "I have a new idea for Y"
- "Brainstorm Z"
- "Refactor A"
- "Fix bug B" (non-trivial)

It exempts trivial edits (single-line tweaks, typo fixes, comment-only
changes).

## Skills

| Skill | Phase | Purpose |
|-------|-------|---------|
| `marten-workflow` | orchestrator | Announces phases, enforces order, hands off to phase skills |
| `research-phase` | 2 | Parallel subagent fact-finding, writes report |
| `review-phase` | 6 | Multi-subagent adversarial review, blocker triage |

## License

MIT
