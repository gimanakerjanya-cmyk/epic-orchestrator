# Brief <id> - <title>

Shape: SHIP / SCOUT
Project: <repo path>
Jira: <KEY or none - if a key is present, follow the epic-orchestrator skill for it>

## Goal
<one paragraph: what done looks like>

## Scope
In scope:
- <...>
Out of scope (do NOT touch):
- <...>

## Acceptance criteria
- [ ] <...>
- [ ] <...>

## Deliverable
SHIP: branch + PR (follow the repo's PR conventions; Jira tasks: the epic-orchestrator PR template)
SCOUT: write your findings to fleet/tasks/<id>/REPORT.md (read-only - edit nothing else)

## Reporting contract
- Report DONE to the captain session with: deliverable link/path, one-line outcome,
  evidence (test counts for SHIP, key findings for SCOUT).
- Report BLOCKED immediately if: a requirement is ambiguous, a gate fails twice,
  access is missing, or the real scope is larger than this brief. State exactly
  what decision or input you need.
- No partial-progress reports. Silence means still working.
