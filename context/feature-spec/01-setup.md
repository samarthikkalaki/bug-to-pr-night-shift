# Feature Spec 01 — Setup

## Goal

A working, empty TypeScript project with CI, a SonarQube Cloud gate
passing on `main`, an MIT licence, and a Dockerfile, so every later spec
has a green pipeline to build on. No product logic.

## Scope

- `npm init`, TypeScript strict, ESM, Node 22.18+ (`"engines"` + `.nvmrc`).
- Folders from `architecture-context.md`: `src/{workflow,steps,adapters,config,log}`,
  `src/cli.ts`, `reports/`, `data/` (git-ignored).
- Scripts: `lint`, `format`, `typecheck`, `test` (vitest, with coverage
  lcov), `build`, `start`.
- `src/config/env.ts`: zod schema for env (`GITHUB_TOKEN`, `TARGET_REPO`
  as `owner/name`, `SONAR_TOKEN`, `SONAR_TARGET_PROJECT_KEY`,
  `TIRION_MODEL`, `NIGHT_WINDOW_HOURS` default 6, `MAX_BUGS` default 8).
  Fails fast with a clear message naming the missing var, never its value.
- `.env.example` with placeholders, `.gitignore` (`.env`, `data/`,
  `node_modules/`, `coverage/`).
- `src/log/logger.ts`: JSONL logger per code-standards.md, with a test.
- `LICENSE` (MIT, Samarth's name, 2026).
- `Dockerfile`: multi-stage, Node 22 slim, `git` installed, non-root user,
  `ENTRYPOINT ["node","dist/cli.js"]`. Tirion CLI install step left as a
  marked TODO for spec 08.
- `.github/workflows/ci.yml`: npm ci → lint → typecheck → test+coverage →
  build → SonarQube Cloud scan → docker build. Pinned action versions.
- `sonar-project.properties` with sources, tests, and lcov path.

## Human steps (agent waits for these)

- Create the SonarQube Cloud org/project for the crew repo, import from
  GitHub, add `SONAR_TOKEN` as a repo secret.
- Confirm which quality gate the event requires.

## Out of scope

- Any adapter, step, or workflow code (specs 02–06).

## Acceptance criteria

- `npm run lint && npm run typecheck && npm test && npm run build` pass
  locally.
- CI green on `main`; SonarQube Cloud shows the gate **Passed** on `main`.
- `docker build .` succeeds; `docker run --rm <img> --help` prints usage.
- Missing env var → process exits non-zero with the var's name in the
  message.
