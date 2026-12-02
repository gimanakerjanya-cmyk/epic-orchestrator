# epic-orchestrator

A Claude Code skill for Jira-driven development: give it a Jira key and it runs the work as an
orchestrated, sequential chain — plan → code → test → review — with Jira as the source of truth
and the ticket key as the identity of every session, branch, commit, and PR.

## What it does

- **Mode from Jira issue type.** An Epic key runs EPIC MODE (baseline audit of existing code/PRs,
  a TASKS.md registry, one chain per child issue, gates between tasks). A Story/Task/Bug key runs
  TASK MODE: a single chain in one session. Sub-tasks become checklist items; spikes stop after
  the research report.
- **Baseline audit first.** Before planning an epic, it reads the Jira ticket, every linked PR
  and document, and the frontend's current contract, then classifies each child task as
  DONE / PARTIAL / NOT DONE / REUSE with file-level evidence.
- **One ticket = one session = one branch = one PR.** Branch `feature/<KEY>-<slug>`, every commit
  subject carries `(<KEY>)`, the PR body's first line links the ticket. No ticket = no PR:
  out-of-scope work is proposed as a new Jira ticket, never smuggled into another ticket's PR.
- **Model routing per stage, tuned for Pro/Team quota.** Opus orchestrates, plans complex work
  (schema, architecture, security, foundation tasks), and reviews complex PRs in a separate
  session. Sonnet does all coding and routine review. Haiku runs the test stage as a subagent.
  Fable is never used.
- **Gates, not vibes.** Build + lint + full DI graph, `trail check` against team learnings,
  unit/e2e tests with classified failures (max 2 fix loops), `/code-review` (+ `/security-review`
  for complex tickets), and an OWASP Top 10 (2021) evidence table in every PR body — placed
  before the Test plan, which records both the first test run and the re-run after review fixes.
- **Jira sync-back at every gate.** Plan summary, PR link, test counts, review verdict, and the
  final synthesis are commented on the ticket; transitions happen only when the evidence passes.
- **Memory in files, not chat.** Epic decisions live in `DECISIONS.md`, per-task handoffs in
  `HANDOFF.md`, and binding technical decisions are saved as Trail learnings
  ([Trail-Code](https://github.com/trailhq/Trail-Code)) so the next session starts informed.

## Files and where they go

Copy into the root of the project repo you want to run it in:

| File in this repo | Destination |
|---|---|
| `SKILL.md` | `.claude/skills/epic-orchestrator/SKILL.md` |
| `pr-body.md` | `.claude/skills/epic-orchestrator/templates/pr-body.md` |
| `tester.md` | `.claude/agents/tester.md` |

## Prerequisites

- Claude Code (Desktop Code tab or CLI) on a Pro/Team plan
- The Atlassian connector/plugin connected (Jira read + comment + transition)
- `git` + `gh` signed in
- Trail-Code installed and initialised in the project repo (`trail init`, `.trail/` committed)
- Project skills the chain calls: `new-feature`, `pre-push-review`, `create-pr`, `create-jira-ticket`

## Usage

In a Claude session opened on the project repo (orchestrator session: Opus, medium effort,
Plan mode for epics; a single Sonnet session is enough for a plain task):

```text
/epic-orchestrator MSL-15    # an Epic key
/epic-orchestrator MSL-174   # a single Task key
```

In EPIC MODE it stops after the baseline audit + TASKS.md and waits for your approval before
starting the first task. Your only other interventions: answering ambiguity stops in PLAN,
escalation decisions after 2 failed gate loops, and approving the epic close.

## Notes

This copy is tuned for one team's Jira instance, ticket range, base branch, and waves
(see the MSL-15 specifics inside `SKILL.md`). Sanitise those before reusing it elsewhere.
