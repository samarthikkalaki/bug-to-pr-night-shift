# Feature Spec 04 — Repro and Fix

## Goal

For one `ready` bug, get Tirion to (a) write a test that fails because of
the bug and (b) fix the source, with deterministic proof at each stage.

## Scope

- `adapters/git.ts`: clone/worktree at base SHA, create branch, diff
  names, file hash, checkout a SHA.
- `adapters/test-runner.ts`: run a command with args and timeout, return
  `{ exitCode, stdout, stderr, durationMs }`.
- `steps/workspace.ts`: fresh workspace under `data/work/<runId>/<n>`,
  branch `night-shift/issue-<n>`, record `baseSha`. Reuses the workspace if
  it already exists for this run (idempotent on resume).
- `steps/repro.ts`: Tirion prompt: "write ONE new test file that fails
  because of this bug; do not change non-test files". Includes triage's
  `suspectFiles` and `reproIdea`.
- `steps/prove-fail.ts`:
  - changed files must all match the target's test glob, else reject.
  - run only the new test file; must exit non-zero.
  - output must look like an assertion failure, not a load error (check
    for the runner's assertion markers; reject `SyntaxError`,
    `Cannot find module`, `is not a function` at import).
  - on reject: one retry, sending the output back to Tirion; then
    `not-reproduced`.
  - on pass: save the test path, its SHA-256, and the failing output.
- `steps/fix.ts`: Tirion prompt: "make the failing test pass by fixing the
  source; do not edit <testPath>; keep the change minimal".
- `steps/prove-pass.ts`:
  - repro test hash unchanged, else reject.
  - repro test passes; full `npm test` passes.
  - on reject: one retry with output; then `fix-failed`.
  - on pass: save passing output and the diff stat.

## Out of scope

- Committing/pushing/PRs (spec 05). Fixing more than one bug at once.

## Acceptance criteria

- Unit tests with a fixture repo containing a known off-by-one bug and a
  scripted fake Tirion: happy path; Tirion edits source during repro
  (rejected); test fails with import error (rejected); Tirion edits the
  test during fix (rejected); suite regression (rejected).
- Manual: one real bug from the fork goes repro → fix with Gemini Flash,
  outputs saved under `data/artifacts/`.
