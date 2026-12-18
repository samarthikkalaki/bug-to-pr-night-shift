# Feature Spec 05 — Verify and Publish (PR + Sonar gate)

## Goal

Turn a proven fix into a draft PR on the target fork, and mark it ready
only when the SonarQube PR gate passes.

## Pre-requisite (human)

- SonarQube Cloud project for the target fork, PR analysis in its GitHub
  Actions (tests with coverage + Sonar scan on `pull_request`).
- Fine-grained `GITHUB_TOKEN` for the fork only: contents RW, pull
  requests RW, issues RW.

## Scope

- `steps/publish.ts`:
  - commit as `fix: <issue title> (#<n>)` with author "Night Shift Bot".
  - `git push --force-with-lease` to `night-shift/issue-<n>` only.
  - find open PR with that head; else create a **draft** PR.
  - PR body: `Fixes #<n>`, summary from Tirion, the repro test path,
    fail-before output (trimmed), pass-after output (trimmed), "Opened by
    Night Shift. Not auto-merged." and the run ID.
- `adapters/sonar.ts`: `getPrGate(projectKey, prNumber)` via
  `GET /api/qualitygates/project_status?projectKey=&pullRequest=`, and
  `getPrIssues(...)` via `/api/issues/search` with `pullRequest=`.
- `steps/gate.ts`:
  - poll every 60 s up to 20 min (configurable) until the analysis exists
    and has a status.
  - `OK` → mark PR ready for review, add `night-shift:done` to the issue.
  - `ERROR` → send the new Sonar issues (rule, file, line, message) to
    Tirion once, re-run prove-pass, push, poll again.
  - still failing or timed out → keep draft, add
    `night-shift:needs-human`, comment the reason.

## Out of scope

- Merging. Reviewing human comments on the PR. Vortex.

## Acceptance criteria

- Unit tests (fake GitHub + Sonar): PR created once across two calls;
  gate OK → ready; gate ERROR → one feedback round then needs-human;
  timeout → needs-human.
- Manual: one real PR on the fork, gate shown on the PR, marked ready by
  the crew.
