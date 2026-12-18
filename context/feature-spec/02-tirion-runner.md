# Feature Spec 02 — Tirion Runner

## Goal

One typed adapter, `src/adapters/tirion.ts`, that every code change goes
through. Steps never spawn Tirion themselves.

## Scope

- `runTirion({ cwd, prompt, timeoutSec, model }) => Promise<TirionResult>`.
- Spawns `tirion --prompt <prompt> --format result-json --timeout <n>`
  with an argument array (no shell string), `cwd` = the issue workspace.
- Parses stdout with a zod schema. Store the raw JSON in
  `data/artifacts/<runId>/<stepId>.tirion.json`.
- Maps exit codes: 0 → ok; 75 → `{ ok:false, retryable:true,
  reason:'provider-lost' }`; timeout → `{ ok:false, retryable:true,
  reason:'timeout' }`; other → `{ ok:false, retryable:false }`.
- After every call, compute the real changed-file list with
  `git status --porcelain` in `cwd`. Never trust Tirion's own claim of what
  it changed or that tests pass.
- Logs `tirion.called` and `tirion.finished` (duration, exit code,
  changed files count).

## Prompt shape (used by specs 03–05)

Each prompt has: role line, task, hard limits (which paths it may touch),
then the issue text inside `<issue>...</issue>` marked as untrusted data,
then extra context (failure output) inside `<context>...</context>`.

## Verify before coding

- Run `tirion --help` and one real headless call in a scratch folder.
  Record the actual result-json fields in this spec before writing the
  zod schema. Do not guess field names.

## Out of scope

- Retry policy (Omega owns it, spec 06). Vortex.

## Acceptance criteria

- Unit tests with a fake `tirion` binary (a small script on `PATH`) cover:
  success, exit 75, timeout, malformed JSON.
- One manual run against a scratch repo with Gemini Flash creates a file
  and returns a parsed result.
