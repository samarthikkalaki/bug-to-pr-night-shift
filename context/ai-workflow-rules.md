# AI Workflow Rules — Bug-to-PR Night Shift

These rules are for the agents that **build** this repo (Tirion, and
Claude Code as a secondary tool). The runtime crew's own rules live in its
prompts, defined in the feature specs.

## Tool roles (hackathon rule)

- Tirion is the main build tool. Most code in this repo is generated
  through Tirion.
- Claude Code may be used for planning, specs, and review. It is credited
  in the README, as the event rules require.

## File access restrictions (hard rule)

- Never read, write, modify, delete, or print `.env`, or any file holding
  a token, key, or credential, for any reason, including debugging. Only
  `.env.example` is touched.
- If a real value is needed to debug, ask the human to run the check.
- A later spec cannot override this. If a spec seems to need `.env`, flag
  it.

## Git (hard rule)

- Never run `git commit`, `git push`, `git reset --hard`, or anything that
  rewrites history. Never open, merge, or close PRs on the crew repo. The
  human does all of that.
- The runtime crew pushing branches to the **target** fork is product
  behaviour defined in spec 05, not something the build agent does by
  hand.

## External tools, MCP servers, skills (hard rule)

- If a feature would benefit from an MCP server (e.g. SonarQube MCP), a
  skill, or any tool not already installed, say which one and why, then
  stop and wait. Never install or authorize it yourself, and never work
  around the wait with an unapproved alternative.

## Host applications (hard rule)

- Never launch, quit, or restart desktop apps (Docker Desktop, Ollama).
  Say what needs to be running and wait.
- You may start/stop this project's own containers for verification, and
  must say what state you left them in.

## Quality gate (hard rule)

- Never weaken the SonarQube quality gate, add exclusions to dodge an
  issue, add `// NOSONAR`, disable a lint rule, or skip a test to make
  something pass. Fix the cause or flag it.

## Before writing any code

- Read `project-overview.md`, `architecture-context.md`,
  `code-standards.md`, `progress-tracker.md`, and the feature spec.
- If the spec lacks a needed detail, stop and ask, or propose one specific
  interpretation and say why. Never pick silently.

## Scope discipline

- Never build anything from "Future scope" unless asked.
- Never expand a feature beyond its spec. Flag the idea instead.
- Do not add dependencies outside the locked list in `code-standards.md`
  without flagging it.

## Honesty (hard rule)

- Never claim a test passed without showing the command and its output.
- Never fake, edit, or "clean up" a run log or report.
- Never describe a feature in README or docs that does not exist yet.

## Code generation

- Keep each change small enough to review in one sitting. Explain what each
  new file does.
- Write the tests in the same change as the code.
- Run `npm run lint`, `npm run typecheck`, `npm test` before saying a unit
  is done, and paste the summary lines.

## Handling review mismatches

- **Minor** (naming, a missing log line): patch in place.
- **Structural** (wrong module boundary, logic in the wrong layer, a
  different approach from the spec): revert and regenerate from the spec.
- Unsure which: flag and ask.

## Progress tracking

- After a spec is implemented and reviewed, add an entry to
  `progress-tracker.md`: what was built, deviations (flagged and
  approved), notes. Keep entries short.
