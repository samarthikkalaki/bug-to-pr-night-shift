# Architecture Context — Bug-to-PR Night Shift

## Two repositories

- **Crew repo** (`samarth1403/bug-to-pr-night-shift`, public, MIT): the
  crew's own code. Its SonarQube Cloud project must pass the quality gate
  on `main` (submission rule).
- **Target repo** (a fork owned by Samarth): where the bugs live and where
  PRs are opened. Has its own GitHub Actions workflow that runs tests and a
  SonarQube Cloud PR analysis on every PR. The crew never pushes to its
  `main`.

## One night, end to end

A night is one Omega workflow run with its own run ID
(`night-YYYY-MM-DD-<n>`). Steps, in order:

1. **intake** — list open issues in the target repo labelled
   `night-shift` and not labelled `night-shift:done`/`night-shift:skipped`.
   Oldest first, cap 8. Store issue numbers + titles + bodies in state.
2. **per bug, in sequence** (one sub-sequence per issue, step IDs suffixed
   with the issue number, e.g. `repro#42`):
   1. **triage** (Omega agent step, no code changes): reads the issue and
      returns `ready` or `needs-info` with a reason and, if ready, the
      likely files. `needs-info` → comment a question on the issue, label
      `night-shift:skipped`, move on.
   2. **workspace** (tool step): fresh clone or worktree of the target
      repo at the current `main` SHA, branch `night-shift/issue-<n>`.
      Records the base SHA.
   3. **repro** (tool step → Tirion): Tirion writes one new test file that
      should fail because of the bug. No source changes allowed.
   4. **prove-fail** (tool step, deterministic): diff must touch only test
      files; run the new test on base SHA; it must fail with an assertion
      failure, not a syntax/import error. Otherwise: one Tirion retry with
      the output, then skip as `not-reproduced`.
   5. **fix** (tool step → Tirion): Tirion changes source to fix the bug.
      It may not edit the repro test.
   6. **prove-pass** (tool step, deterministic): repro test passes, full
      suite passes, repro test file unchanged since prove-fail (hash
      check). Otherwise: one Tirion retry with the output, then skip as
      `fix-failed`.
   7. **publish** (tool step): commit, push branch, open a **draft** PR
      (or find the existing one for that branch). PR body has the issue
      link, the fail-before output, the pass-after output.
   8. **gate** (tool step): wait for the target repo's CI and SonarQube PR
      analysis; poll the gate status with a timeout. Fail → send the new
      Sonar issues to Tirion once, push, poll again. Pass → mark PR ready
      for review and label issue `night-shift:done`. Still failing → leave
      PR as draft, label `night-shift:needs-human`.
3. **report** — write `reports/night-YYYY-MM-DD.md` from the run state.
4. **idle-poll** — if the window (6 h) hasn't ended, wait and check for
   newly labelled issues every 15 min, then loop to step 2 for them. This
   is how a short queue still yields an honest 6-hour unattended run.

## Who does what (integration rule)

- **Omega** owns order, state, retries, checkpoints, and resume. It is the
  only orchestrator.
- **Tirion** makes every code change. No other component writes code into
  the target repo. Called headless from tool steps via the Tirion runner.
- **SonarQube** decides whether a PR is good enough to be ready. Nothing
  becomes ready until the gate passes.
- **Deterministic checks** (test runs, diff scope, hash) decide whether a
  bug is reproduced and fixed. LLM output is never trusted on its own
  (Tirion may claim tests pass; we re-run them ourselves).

## Module boundaries (`src/`)

- `workflow/` — the Omega workflow definition and runner setup (steps,
  agents list, checkpoint store, resume entry point). No GitHub/Tirion
  client code here; it calls the modules below through tools.
- `steps/` — one file per step's logic (`intake`, `triage`, `workspace`,
  `repro`, `prove-fail`, `fix`, `prove-pass`, `publish`, `gate`,
  `report`). Pure functions of (input, adapters) → output.
- `adapters/` — thin wrappers around one external system each:
  `github.ts` (Octokit), `tirion.ts` (spawn + parse result-json),
  `sonar.ts` (Web API), `git.ts` (git CLI), `test-runner.ts` (run a
  command, capture exit code + output). No business logic.
- `config/` — load and validate env with zod. Fails fast at startup.
- `log/` — JSONL run logger (one line per event, with run ID and step ID).
- `cli.ts` — `night-shift run`, `night-shift resume <runId>`,
  `night-shift report <runId>`.

Steps talk to external systems only through `adapters/`.

## State and checkpoints

- Run state is a plain JSON-serialisable object: run ID, window end time,
  queue, and per-issue record `{ issue, status, baseSha, branch, prNumber,
  attempts, outputs }`.
- Omega saves a checkpoint after every step to `data/checkpoints/<runId>/`
  (write to a temp file, then rename). The volume is mounted outside the
  container so it survives a kill.
- Resume: `night-shift resume <runId>` loads the latest checkpoint and
  continues. Finished steps do not run again. The step that was in flight
  may run again, so every step with side effects is idempotent (below).

## Idempotency (every side effect is safe to repeat)

- Branch name is fixed per issue: `night-shift/issue-<n>`.
- Before opening a PR, look up an open PR with that head branch; reuse it.
- Comments carry a hidden marker `<!-- night-shift:<runId>:<step> -->`;
  check for it before posting.
- Labels are set, not toggled.
- Push uses `--force-with-lease` to the crew's own branch only.

## Pull-the-plug drill

- `PAUSE_FOR_DRILL=<stepId>` makes the run sleep inside that step, so the
  video can `docker kill` the container at a known point.
- After restart with `resume`, the run log must show the finished steps
  were not repeated (no second `step.started` for them).

## Morning report shape

`reports/night-YYYY-MM-DD.md`:

1. Headline: N bugs in, X PRs ready, Y need a human, Z skipped.
2. Table: issue, outcome, PR link, gate status, time taken.
3. Per bug: one paragraph — what the bug was, the repro test name, the
   fail-before line, the pass-after line.
4. Questions for you: every `needs-info` and `not-reproduced` with the
   reason.
5. Run facts: run ID, start/end, resumes, model calls, est. cost.

## Deployment

- One Docker image (Node 22 base, git, Tirion CLI, the crew). Runs as a
  non-root user.
- Secrets come from env at runtime (`GITHUB_TOKEN`, `SONAR_TOKEN`,
  model key). Never baked into the image or committed.
- Small VM, `docker run` with mounted `data/` and `reports/` volumes;
  started nightly by cron (or Omega's scheduled-agent pattern, recipe 41).
- GitHub token is fine-grained, scoped to the target fork only.
