# ai-working-style

See [WORKING_STYLE.md](WORKING_STYLE.md) for cross-project working preferences. This project follows them.

## What this project is

A documentation-only repo. The primary artifact is `WORKING_STYLE.md` — a portable, non-project-specific working style document for AI coding tools. The `starters/` directory contains ready-to-use context files (one per tool) that reference it.

There is no build, no test suite, and no linter. "Quality gates" for this project means: does the document read clearly, is it internally consistent, and do the starter files accurately reflect what the README says?

## Structure

| File / directory | Purpose |
|---|---|
| `WORKING_STYLE.md` | The working style document itself — the main artifact |
| `starters/CLAUDE.md` | Starter context file for Claude Code |
| `starters/AGENTS.md` | Starter context file for OpenAI Codex |
| `starters/GEMINI.md` | Starter context file for Gemini |
| `starters/.cursorrules` | Starter context file for Cursor |
| `starters/copilot-instructions.md` | Starter context file for GitHub Copilot (goes in `.github/`) |
| `README.md` | Usage instructions and framing for external readers |

## Editing guidelines

- Changes to `WORKING_STYLE.md` may require corresponding updates to `README.md` (if the section table or framing is affected) or the starter files (if the reference text changes).
- The starter files are minimal by design — they reference `WORKING_STYLE.md` rather than duplicating it. Keep them that way.
- This project is self-referential: the conventions in `WORKING_STYLE.md` apply here too.
