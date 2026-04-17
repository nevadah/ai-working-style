# ai-working-style

A portable working style document for AI coding tools — Claude Code, Cursor, GitHub Copilot, and similar.

Drop `WORKING_STYLE.md` into any project (or your global AI config) to give the AI consistent, opinionated instructions about how to work: branch hygiene, quality gates, issue tracking, session completion, code style, and response style.

## What's in it

| Section | What it covers |
|---|---|
| Branch Hygiene | Verify previous PR merged; always pull from main before branching |
| Quality Gates | Lint + tests + doc audit before every PR; never defer doc updates |
| Issue Tracking | Use the project's real tracker; ask at session start if unclear; file issues before writing code |
| Session Completion | Mandatory push before declaring work done; file follow-up issues |
| Code Style | No scope creep, no speculative abstractions, no shims, no unsolicited cleanup |
| Response Style | Terse; no trailing summaries; no emojis; no session-start acknowledgements |

## How to use it

**Per-project:** Copy `WORKING_STYLE.md` into the repo root and reference it from the tool's context file:

```markdown
<!-- in CLAUDE.md, AGENTS.md, or .cursorrules -->
See WORKING_STYLE.md for cross-project working preferences.
```

**Global (applies to every project automatically):**

| Tool | What to do |
|---|---|
| Claude Code | Append contents to `~/.claude/CLAUDE.md` |
| Cursor | Add to `.cursorrules` in your home directory |
| GitHub Copilot | Add to `.github/copilot-instructions.md` |

## License

Apache-2.0 — Nevada Hamaker
