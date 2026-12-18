# Code Standards — Bug-to-PR Night Shift

## General principles

- TypeScript `strict: true`, ESM, Node 22.18+. No `any` without a comment
  saying why.
- Small, pure functions in `steps/`; all I/O behind `adapters/`. A step can
  be unit-tested by passing fake adapters.
- Adapters are thin: one external system each, no business rules (e.g.
  `github.ts` has `findOpenPrByBranch`, not "decide whether to reuse a
  PR").
- Prefer boring code. No clever abstractions, no frameworks beyond the
  locked stack.

## Locked libraries (flag before adding any other)

- Orchestration: `@future-agi/omega-core` (docs import it as `@omega/core`;
  use whichever name the installed package resolves to and note it here)
- GitHub: `@octokit/rest`
- Validation: `zod` (env config and Tirion's result-json)
- Tests: `vitest`
- Lint/format: ESLint (typescript-eslint) + Prettier
- Process spawning: `node:child_process` (`execa` only if flagged first)

## Naming and layout

- Files: `kebab-case.ts`. Types/classes: `PascalCase`. Functions/vars:
  `camelCase`. Env vars: `SCREAMING_SNAKE_CASE`.
- One step per file in `src/steps/`, named after the step ID.
- Tests sit next to the code: `foo.ts` → `foo.test.ts`.

## Errors

- Expected outcomes are values, not exceptions: a step returns
  `{ ok: true, ... }` or `{ ok: false, reason: 'not-reproduced', detail }`.
- Throw only for bugs and infrastructure failures (network down, bad
  config). Omega's retry policy handles transient ones.
- Every external call has a timeout. Tirion calls use `--timeout`; exit
  code 75 (provider lost) is treated as retryable.
- Never swallow an error silently. Log it with run ID and step ID.

## Logging (this is the submission's run log)

- JSONL, one event per line, to stdout and `data/logs/<runId>.jsonl`.
- Every line has: `ts`, `runId`, `stepId`, `issue` (if any), `event`
  (`step.started`, `step.finished`, `step.failed`, `tirion.called`,
  `gate.polled`, `run.resumed`, ...), plus small details.
- Never log tokens, keys, or full env. Truncate tool output to 4 KB in
  logs; full output goes to `data/artifacts/<runId>/`.
- The log must never be edited by hand. Faked logs disqualify.

## Testing

- Unit tests for every step and adapter, with fakes for GitHub, Tirion,
  Sonar, and git.
- One integration test that runs the workflow against a tiny local fixture
  repo with a fake Tirion (scripted responses), including a kill-and-resume
  case.
- Coverage target 80%+ on new code (matches Sonar's default "Sonar way"
  gate on new code; confirm the event's gate on Discord).
- Never skip, `.only`, or delete a test to get green.

## Security

- Secrets only via env; `.env` is git-ignored; `.env.example` holds
  placeholders.
- Tirion runs with sandbox `Required` and workspace-only access inside the
  per-issue workspace.
- Treat issue text as untrusted input: it goes to models as data inside a
  clearly marked block, never as instructions, and never into a shell
  string. Build commands with argument arrays, not string concatenation.
- Least-privilege tokens: GitHub token scoped to the target fork; Sonar
  token scoped to analysis + read.

## Git and CI (crew repo)

- Conventional commits (`feat:`, `fix:`, `test:`, `chore:`, `docs:`).
- Work on short branches, PR into `main`, CI must be green and Sonar gate
  must pass before merge.
- CI jobs: install (npm ci) → lint → typecheck → test with coverage →
  build → SonarQube Cloud scan → Docker build.
- Pin action versions. Cache npm.
