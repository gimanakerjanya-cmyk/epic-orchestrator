# epic-orchestrator + helmsman

Two combined agent skills for orchestrated development, written to the open
**Agent Skills standard** ([agentskills.io](https://agentskills.io)) - plain
`SKILL.md` folders that work across coding-agent tools (Claude Code, Codex,
Gemini CLI, Cursor, Copilot, and the other adopters of the standard), not just
one vendor's. Tool-specific mechanics live in thin files under `adapters/`;
the procedures themselves are tool-agnostic.

- **`helmsman`** — a captain-style orchestrator session: one pinned session receives
  free-form requests, splits them into SHIP tasks (end in a PR) and SCOUT tasks
  (end in a report), dispatches each to its own crewmate session with an isolated
  git worktree, supervises by report only (never polls), caps concurrency to
  protect the shared plan quota, and reports back as decision/result cards.
- **`epic-orchestrator`** — the delivery procedure for Jira work, used by the captain
  for any task that names a Jira key, and also invocable on its own: Jira-driven
  epics and tasks run as orchestrated, sequential chains — plan → code → test →
  review — with Jira as the source of truth and the ticket key as the identity of
  every session, branch, commit, and PR.

## epic-orchestrator: what it does

- **Mode from Jira issue type.** An Epic key runs EPIC MODE (baseline audit of existing
  code/PRs, a TASKS.md registry, one chain per child issue, gates between tasks). A
  Story/Task/Bug key runs TASK MODE: a single chain in one session. Sub-tasks become
  checklist items; spikes stop after the research report.
- **Baseline audit first.** Before planning an epic, it reads the Jira ticket, every
  linked PR and document, and the frontend's current contract, then classifies each
  child task as DONE / PARTIAL / NOT DONE / REUSE with file-level evidence.
- **One ticket = one session = one branch = one PR.** Branch `feature/<KEY>-<slug>`,
  every commit subject carries `(<KEY>)`, the PR body's first line links the ticket.
  No ticket = no PR: out-of-scope work is proposed as a new Jira ticket, never
  smuggled into another ticket's PR.
- **Model routing by tier, not by vendor.** The skills speak in tiers - A (strongest
  reasoning: orchestration, complex plans, security reviews), B (capable coding:
  all coding and routine review), C (fastest/cheapest: test execution, exploration) -
  and each adapter maps the tiers to that tool's models. This keeps plan-quota burn
  low on any subscription.
- **Gates, not vibes.** Build + lint + full DI graph, `trail check` against team
  learnings, unit/e2e tests with classified failures (max 2 fix loops), a code-review
  pass (+ a security-review pass for complex tickets), and an OWASP Top 10 (2021)
  evidence table in every PR body — placed before the Test plan, which records both
  the first test run and the re-run after review fixes.
- **Jira sync-back at every gate.** Plan summary, PR link, test counts, review verdict,
  and the final synthesis are commented on the ticket; transitions happen only when
  the evidence passes.
- **Memory in files, not chat.** State lives under `.orchestrator/` (epic registry,
  decisions, per-task handoffs) and `fleet/` (captain backlog), and binding technical
  decisions are saved as Trail learnings ([Trail-Code](https://github.com/trailhq/Trail-Code))
  so the next session - in any tool - starts informed.
- **Close-out artifact per epic, ticket page per task.** Each finished task generates
  a ticket page (from `references/ticket-page.md`): its standalone technical
  documentation - full API spec with examples, business rules with simulation
  results, frontend impact, test & review evidence - presented as a document and
  linked from Jira. When an epic closes, the orchestrator compiles one consolidated
  artifact (from `references/epic-close-artifact.md`): flow diagrams, architecture
  and data model, full API documentation, every business rule with its coverage,
  case simulations with verdicts, the decision log, every new environment variable,
  an ordered deployment runbook, open items - plus a runnable Postman collection +
  environment covering the epic's e2e flows, generated from the merged routes and
  the final e2e specs so the flows can be re-run from Postman or Newman anywhere.

## Layout (Agent Skills standard)

```text
.agents/skills/
├─ epic-orchestrator/
│  ├─ SKILL.md                  # name + description frontmatter, procedure body
│  └─ references/               # loaded on demand, per the standard
│     ├─ pr-body.md             # PR body template
│     ├─ ticket-page.md         # per-task documentation template
│     ├─ epic-close-artifact.md # epic close-out template
│     └─ tester-role.md         # TEST stage role brief (Tier C)
└─ helmsman/
   ├─ SKILL.md
   └─ references/
      ├─ BACKLOG.md             # fleet backlog template
      └─ brief.md               # crewmate brief template
adapters/                       # one thin file per tool: install path, tier map, quirks
```

Frontmatter is kept to the standard's fields (`name`, `description`) so the same
folders validate with the reference validator:

```bash
pip install skills-ref
agentskills validate .agents/skills/epic-orchestrator
agentskills validate .agents/skills/helmsman
```

## Install

The canonical location is `.agents/skills/` - several tools (Codex and other
adopters) scan it natively. Where a tool scans its own folder, copy or symlink
the two skill folders there; the per-tool details are in `adapters/`:

| Tool | Where the skills go | Adapter |
|---|---|---|
| Codex | `.agents/skills/` (native) | [adapters/codex.md](adapters/codex.md) |
| Claude Code | `.claude/skills/` (copy/symlink) | [adapters/claude-code.md](adapters/claude-code.md) |
| Gemini CLI | inside an extension's `skills/` | [adapters/gemini-cli.md](adapters/gemini-cli.md) |
| Cursor | `.cursor/skills/` (copy/symlink) | [adapters/cursor.md](adapters/cursor.md) |
| Copilot / Kiro / others | `.github/skills/`, `.kiro/skills/`, or the tool's folder | [adapters/generic.md](adapters/generic.md) |

Keep the target repo's own rules in a root `AGENTS.md`; tools that want their own
filename get a one-line import of it (`@AGENTS.md` in `CLAUDE.md` / `GEMINI.md`),
never a drifting copy. The captain session's home folder holds the live fleet state
(`fleet/BACKLOG.md`, `fleet/DECISIONS.md`, `fleet/tasks/...`), created from the
helmsman references on first run.

## Prerequisites

- A coding-agent tool that supports the Agent Skills standard (or accepts the
  SKILL.md body as session instructions - see adapters/generic.md)
- Jira access for the agent (connector/MCP or API) - read + comment + transition
- `git` + `gh` signed in
- Trail-Code installed and initialised in the project repo (`trail init`, `.trail/` committed)
- Project skills the chain calls: `new-feature`, `pre-push-review`, `create-pr`, `create-jira-ticket`

## Usage

In a session opened on the project repo (orchestrator session: Tier A, medium effort,
plan mode for epics; a single Tier B session is enough for a plain task), invoke the
skill with a Jira key - in Claude Code:

```text
/epic-orchestrator PROJ-15   # an Epic key
/epic-orchestrator PROJ-174  # a single Task key
```

In EPIC MODE it stops after the baseline audit + TASKS.md and waits for your approval
before starting the first task. Your only other interventions: answering ambiguity
stops in PLAN, escalation decisions after 2 failed gate loops, and approving the
epic close.

For the captain pattern instead, open one long-lived session on a home folder, invoke
`helmsman`, and then just talk to it: it dispatches crewmate sessions for each request
and only comes back with decision cards and finished results. Any request that names
a Jira key is automatically routed through epic-orchestrator.

## Notes

This copy is tuned for one team's Jira instance, ticket range, base branch, and waves
with placeholder ticket keys (PROJ-*); set your own project's keys, base branch,
and Jira URL inside `SKILL.md` when you adopt it.
