# Project Overview — Bug-to-PR Night Shift

## Goal

File bugs in the evening, wake up to proven fixes.

A maintainer labels GitHub issues `night-shift` before bed. Overnight, a
small crew of AI agents works through them unattended. For each bug the
crew writes a test that reproduces it (and proves it fails on `main`),
writes the fix, proves the test now passes and nothing else broke, checks
the SonarQube quality gate, and opens a pull request. Nothing is ever
merged by the crew. In the morning the maintainer reads one report: what
was fixed, what was skipped and why, and what needs a human.

Built for the WeMakeDevs "Night Shift" hackathon (Dec 17–23, 2026). Built
with Tirion, run on Omega, gated by SonarQube Cloud.

## Why this is useful (the "would a real team run it" pitch)

- The proof is deterministic, not an LLM's opinion: a test that fails
  before and passes after, plus the full suite, plus the Sonar gate.
- The labelling step is the human's approval. The crew never picks work on
  its own and never merges.
- A bug it can't reproduce is reported back as a question, not guessed at.

## Development approach: spec-driven, agentic

Context files hold the durable decisions (scope, architecture,
conventions, workflow rules). Numbered feature specs in
`context/feature-spec/` map 1:1 to implementation units and are locked
before code is generated. Every generated change is reviewed against its
spec, then logged in `progress-tracker.md`.

## Tech stack + why

- **TypeScript on Node 22.18+ (ESM)** — Omega's minimum Node version; one
  language for crew, tests, and tooling.
- **Omega (`@future-agi/omega-core`)** — orchestrates the crew as a durable
  workflow: one step per stage, a checkpoint after every step, resume after
  a crash without repeating finished steps.
- **Tirion (headless: `tirion --prompt ... --format result-json`)** — the
  only thing that edits code. Omega sends every code change (repro test,
  fix, gate-feedback fix) to Tirion.
- **SonarQube Cloud** — quality gate on this repo's `main`, and the PR gate
  on every crew PR in the target repo. A PR is only marked ready when its
  gate passes.
- **GitHub REST API (`@octokit/rest`)** — read labelled issues, push
  branches, open draft PRs, comment.
- **Gemini Flash (free tier)** via Tirion and Omega during development. A
  small Claude Haiku budget (≤ $5 to start) only if Gemini is not good
  enough for the official 6-hour run.
- **Docker** — the crew ships as one image and runs on a small VM.
- **GitHub Actions** — CI on this repo: lint, typecheck, tests, build,
  Sonar scan, image build.

## Locked MVP scope (nothing added mid-build)

1. Setup: TS project, CI, SonarQube Cloud gate passing on `main`, MIT
   licence, Dockerfile.
2. Tirion runner: one typed wrapper around headless Tirion.
3. Intake + triage: fetch `night-shift` issues from the target repo,
   triage each as `ready` or `needs-info`.
4. Repro + fix: Tirion writes a failing repro test, then the fix.
5. Verifier + PR: deterministic fail-before/pass-after, full suite, open a
   draft PR, poll the Sonar PR gate, mark ready only on pass.
6. Omega workflow + resume: the whole night as one durable run with a
   checkpoint per step; pull-the-plug drill.
7. Morning report: one Markdown file per night.
8. Deploy + overnight run: Docker on a VM, ≥ 6-hour unattended run with a
   JSONL run log.
9. Submission: README, demo script and video, writeup.

## Limits (locked)

- At most 8 bugs per night, processed one at a time.
- One fix attempt plus one retry per bug (retry gets the failure output).
- One gate-feedback round per PR (Sonar issues sent back to Tirion once).
- Real bugs from the target repo only. No seeded or fake bugs.

## Target repo

A fork, owned by Samarth, of a small open-source TypeScript/Node project
with a working test suite. The crew only ever touches that fork.
**Open decision:** which project. Pick it before spec 03.

## Explicitly rejected approaches

- An LLM "verifier" agent deciding whether a fix is correct. Proof comes
  from test runs and the Sonar gate.
- Auto-merge, in any form.
- Our own SQLite checkpoint layer. Omega's durable runs do this.
- Seeding the target repo with planted bugs for the demo.

## Future scope (not part of this build)

- Web UI or dashboard
- HTML morning report
- Per-fix risk note in the PR
- Parallel bug processing
- Multiple target repos
- Languages other than TypeScript/JavaScript targets
- Slack/email delivery of the report
- Anything not in the 9 locked items above
