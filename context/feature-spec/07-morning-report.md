# Feature Spec 07 — Morning Report

## Goal

One Markdown file a maintainer can read in two minutes with coffee. (Also
competes for "Best Morning Report".)

## Scope

- `steps/report.ts`: pure function `renderReport(runState) => string`,
  plus a writer to `reports/night-YYYY-MM-DD.md`.
- Sections and order exactly as in `architecture-context.md` ("Morning
  report shape").
- Every claim links to evidence: PR URL, issue URL, Sonar gate URL, path of
  the saved fail/pass output.
- Also post the headline + table as a comment on a pinned "Night Shift
  log" issue in the fork (one comment per night, marker-protected).
- `night-shift report <runId>` regenerates it from the checkpoint.

## Out of scope

- HTML report, email/Slack.

## Acceptance criteria

- Snapshot test over a fixture run state with one of each outcome (done,
  needs-human, not-reproduced, fix-failed, needs-info).
- Report renders readably on GitHub (check on a real night).
- Numbers in the headline match the table (tested).
