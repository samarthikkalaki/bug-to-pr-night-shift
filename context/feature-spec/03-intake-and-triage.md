# Feature Spec 03 — Intake and Triage

## Goal

Turn "issues labelled `night-shift`" into a queue of bugs the crew will
attempt, and a list of questions for the ones it shouldn't.

## Pre-requisite (human)

- Pick the target project and fork it. It must have `npm test` that passes
  on `main` and real open bugs (pick 8–12 small, clearly described ones,
  label them `night-shift` in the fork, copying issue text with a link to
  the upstream issue).
- Create labels: `night-shift`, `night-shift:done`, `night-shift:skipped`,
  `night-shift:needs-human`.

## Scope

- `adapters/github.ts`: `listIssues(label)`, `getIssue`, `addLabels`,
  `commentOnce(issue, marker, body)`.
- `steps/intake.ts`: open issues with `night-shift`, excluding ones with
  any `night-shift:*` outcome label; oldest first; cap `MAX_BUGS`.
- `steps/triage.ts`: an Omega **agent step** (model call, no code
  changes). Input: issue title + body (as untrusted data) + repo file
  tree. Output (zod-validated JSON): `{ verdict: 'ready'|'needs-info',
  reason, suspectFiles: string[], reproIdea }`.
- `needs-info` → comment the question with a marker, add
  `night-shift:skipped`.
- Deterministic pre-check before the model: skip issues with empty body or
  labelled `question`/`enhancement`, reason `not-a-bug`.

## Out of scope

- Fetching issues from upstream automatically. Multiple repos.

## Acceptance criteria

- Unit tests with fake GitHub: cap, ordering, exclusion of done/skipped,
  comment not duplicated on a second call.
- Triage output that fails zod validation is treated as `needs-info` with
  reason `triage-unparseable` (never crashes the night).
- Manual: run intake + triage against the real fork; log shows each
  verdict.
