# ai-working-style

A portable working style document for AI coding tools — Claude Code, Cursor, GitHub Copilot, Codex, Gemini, and similar.

`WORKING_STYLE.md` gives any AI consistent, opinionated instructions about how to work: branch hygiene, quality gates, issue tracking, session completion, code style, and response style.

## What's in it

| Section | What it covers |
|---|---|
| Branch Hygiene | Verify previous PR merged; always pull from main before branching |
| Quality Gates | Lint + tests + doc audit before every PR; never defer doc updates |
| Issue Tracking | Use the project's real tracker; ask at session start if unclear; file issues before writing code |
| Session Completion | Mandatory push before declaring work done; file follow-up issues |
| Code Style | No scope creep, no speculative abstractions, no shims, no unsolicited cleanup |
| Response Style | Terse; no trailing summaries; no emojis; no session-start acknowledgements |

## How it fits together

`WORKING_STYLE.md` is intentionally not project-specific. It defines preferences that apply across every project: how to handle branches, when to run tests, how to track issues, what code style to follow, and how to communicate. Think of it as a shared baseline loaded alongside whatever project-specific context file your tool uses.

Project-specific context — what the project does, its stack, its conventions, its issue tracker, deployment details — goes in the tool's own context file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules`, etc.). That file can also override anything in `WORKING_STYLE.md` when a project has different requirements.

The two files are meant to coexist, not compete.

## New project

Copy the appropriate starter file from `starters/` into your project, then get `WORKING_STYLE.md` locally:

```bash
curl -o WORKING_STYLE.md https://raw.githubusercontent.com/nevadah/ai-working-style/main/WORKING_STYLE.md
```

| Tool | Starter file | Where it goes |
|---|---|---|
| Claude Code | `starters/CLAUDE.md` | project root as `CLAUDE.md` |
| OpenAI Codex | `starters/AGENTS.md` | project root as `AGENTS.md` |
| Gemini | `starters/GEMINI.md` | project root as `GEMINI.md` |
| Cursor | `starters/.cursorrules` | project root as `.cursorrules` |
| GitHub Copilot | `starters/copilot-instructions.md` | `.github/copilot-instructions.md` |

Each starter has a placeholder section for project-specific context. Fill that in and you're done.

**Claude Code only:** the starter `CLAUDE.md` includes a bootstrap instruction so Claude will fetch `WORKING_STYLE.md` automatically if it's missing — no manual curl needed.

## Existing project

If you already have a context file for your tool, just add `WORKING_STYLE.md` to the project root and append one line to your existing file:

```
See WORKING_STYLE.md for cross-project working preferences.
```

Get `WORKING_STYLE.md`:

```bash
curl -o WORKING_STYLE.md https://raw.githubusercontent.com/nevadah/ai-working-style/main/WORKING_STYLE.md
```

## Global config (applies to every project automatically)

| Tool | What to do |
|---|---|
| Claude Code | Append contents to `~/.claude/CLAUDE.md` |
| Cursor | Add to `.cursorrules` in your home directory |
| GitHub Copilot | Add to `.github/copilot-instructions.md` |

## Using this as your own baseline

This document reflects Nevada Hamaker's working style as it has evolved through real use of AI coding tools. You're welcome to use it, but treat it as a starting point — not every preference will match yours.

If you want to adapt it for yourself:

1. Fork this repo (or copy `WORKING_STYLE.md` into your own).
2. Open a session with your AI coding tool and say something like:

   > "Read WORKING_STYLE.md. Based on what you know about how I prefer to work — from our conversation history, your memory, or anything I've told you — identify anything that doesn't match my style and suggest changes."

3. Review the suggestions and apply what fits. Discard the rest.

The document will drift toward your own preferences over time as you correct and refine it. That's the point.

## License

Apache-2.0 — Nevada Hamaker
