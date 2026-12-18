# AGENTS.md

Entry point for any AI coding agent working in this repository (Tirion is
the main build tool; Claude Code is a secondary tool, credited in the
README). Read this first, every session.

## What this project is

Bug-to-PR Night Shift: you label GitHub bugs `night-shift` in the evening,
and an agent crew turns each one into a proven fix overnight. Every PR it
opens carries a test that fails before the fix and passes after it. Full
details: `context/project-overview.md`. Read it before doing anything else.

## Before writing any code, always read (in order)

1. `context/project-overview.md`
2. `context/architecture-context.md`
3. `context/code-standards.md`
4. `context/ai-workflow-rules.md`
5. `context/progress-tracker.md` (what is already done)
6. The feature spec in `context/feature-spec/` for the unit being built

This file is a pointer, not a substitute for the files above.

## Hard rules (apply for the lifetime of this repo)

- Never read, write, modify, delete, or print the `.env` file, or any file
  holding a token or key. Only `.env.example` is touched.
- Never run `git commit`, `git push`, or open/merge a PR on this repo. The
  human does that.
- Never install or authorize an MCP server, skill, or external tool. Say
  what is needed and wait.
- Never weaken the SonarQube quality gate, skip a test, or disable a lint
  rule to make something pass.
- Scope is locked (see `project-overview.md`). Anything outside it: stop and
  flag it.

Full detail: `context/ai-workflow-rules.md`.
