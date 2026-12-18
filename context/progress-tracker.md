# Progress Tracker — Bug-to-PR Night Shift

Updated after each feature spec is implemented and reviewed, not before.
Single source of truth for what is actually done.

## How to log an entry

### [NN] - feature-name

- **Status:** Done
- **What was built:** one or two lines
- **Deviations from spec:** flagged and approved deviations, or "None"
- **Notes:** tradeoffs, follow-ups moved to future scope

Keep each entry under ~15 lines. Long investigations go in
`docs/notes/NN-*.md` and are linked from here.

## Status legend

- **Not started** · **Spec drafted** · **Spec locked** · **In progress** ·
  **Done** · **Blocked**

## Plan (target dates, IST evenings, ≤ 6 h each)

| Spec | Unit | Target |
| ---- | ---- | ------ |
| 01 | setup (CI, Sonar, Docker, licence) | Dec 19 |
| 02 | tirion-runner | Dec 19 |
| 03 | intake-and-triage | Dec 19 |
| 04 | repro-and-fix | Dec 20 |
| 05 | verify-and-publish | Dec 20 |
| 06 | omega-workflow-and-resume | Dec 20 |
| 07 | morning-report | Dec 21 |
| 08 | deploy-and-overnight-run (official 6 h run night of Dec 21) | Dec 21 |
| 09 | submission | Dec 22 (submit by Dec 23, 6 PM) |

If behind: cut the idle-poll loop and gate-feedback round first, then the
second Tirion retry. Never cut the fail-before/pass-after proof, the
resume drill, or the 6-hour run.

## MVP progress

### 01 - setup
- **Status:** Spec drafted

### 02 - tirion-runner
- **Status:** Spec drafted

### 03 - intake-and-triage
- **Status:** Spec drafted (blocked on picking the target repo)

### 04 - repro-and-fix
- **Status:** Spec drafted

### 05 - verify-and-publish
- **Status:** Spec drafted

### 06 - omega-workflow-and-resume
- **Status:** Spec drafted

### 07 - morning-report
- **Status:** Spec drafted

### 08 - deploy-and-overnight-run
- **Status:** Spec drafted

### 09 - submission
- **Status:** Spec drafted

## Open verifications

- Which quality gate the event requires (ask on Discord).
- Omega package import name that resolves after `npm install`.
- Whether Tirion reads `AGENTS.md` automatically (else paste it into the
  Tirion project instructions).
- Gemini free-tier rate limits are enough for 8 bugs in one night.
