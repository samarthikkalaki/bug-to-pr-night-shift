# Feature Spec 09 — Submission

## Goal

Everything the judges need, true and verifiable. Submit by Dec 23, 6 PM
IST (hard close 11:59 PM).

## Scope

- README: what it does (one paragraph), architecture diagram (Mermaid),
  how Tirion, Omega and SonarQube work together, quickstart, the official
  run's log + report links, the drill, limits, honest "what it doesn't do",
  AI tools used (Tirion main; Claude Code for specs/review), licence.
- SonarQube Cloud link with gate passing on `main`.
- Run log file from the official run committed under `runs/` (unchanged).
- Demo video ≤ 3 min (script in `docs/demo-script.md`): 20 s problem →
  40 s Tirion building/being called → 60 s pull-the-plug (kill, resume,
  log shows no repeats) → 40 s morning report + a ready PR with Sonar
  gate → 20 s wrap.
- Writeup mapped to judging: Tirion+Sonar 25, Omega 25, integration 20,
  real team 20, demo 10.

## Acceptance criteria

- Every README claim maps to a file, link, or log line.
- `git grep` for tokens/keys finds nothing; repo history has no secrets.
- Video under 3:00, shows Tirion, running agents, and the resume test.
