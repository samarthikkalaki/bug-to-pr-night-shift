# Feature Spec 06 — Omega Workflow and Resume

## Goal

Run the whole night as one durable Omega workflow, with a checkpoint after
every step, so a killed container resumes without repeating finished work.

## Reference

Omega cookbook 39 (crash-safe workflow), 46 (planner/solver/verifier
team), 41 (nightly scheduled agent); docs "Resume after a crash" and
"Save checkpoints to your own store". Read them before coding.

## Scope

- `src/workflow/night.ts`: `defineWorkflow` with the steps in
  `architecture-context.md`. Tool steps wrap `steps/*` via a
  `ToolRegistry`; triage is an `agentStep`. Every agent is listed in the
  runner's `agents` array (else "unknown agent").
- Per-bug loop: process the queue one bug at a time; each bug's steps have
  IDs suffixed with the issue number.
- Retry policy on tool steps: `maxAttempts: 2` for Tirion steps on
  retryable results, with backoff.
- Checkpoint store: on `workflow.checkpointed`, write to
  `data/checkpoints/<runId>/latest.json` via temp file + rename.
- Tool journal: configure Omega's durable tool journal if available; if
  not, rely on the idempotency rules in architecture-context.md (and
  document that `OMEGA_WORKFLOW_TOOL_JOURNAL_ABSENT` is expected).
- `cli.ts`: `run` (new run ID), `resume <runId>` (same run ID, from the
  saved checkpoint; logs `run.resumed`).
- Drill: `PAUSE_FOR_DRILL=<stepId>` sleeps inside that step until killed.
- Window: stop starting new bugs after `NIGHT_WINDOW_HOURS`; finish the
  bug in progress, then report.

## Out of scope

- Parallel bugs. Scheduling (spec 08).

## Acceptance criteria

- Integration test: fixture repo + fake Tirion; kill the child process
  during `fix#1`; resume; log shows `intake`, `triage#1`, `repro#1`,
  `prove-fail#1` each started exactly once; final state correct; only one
  PR created.
- Manual drill with Docker: `docker kill` mid-run, `docker run ... resume
  <runId>`, same result.
