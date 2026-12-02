---
name: epic-orchestrator
description: Run Jira-driven development as an orchestrated, sequential chain. Use when the user gives a Jira key (Epic, Story, Task, or Bug) and wants it planned, coded, tested, reviewed, and synced back to Jira. Epics are decomposed from their child issues with a baseline audit of existing code/PRs; each ticket gets one session, one branch, and one PR. Models are routed per stage (Opus orchestrator/plans/reviews of complex work, Sonnet coding, Haiku testing) to minimise plan-quota burn.
---

You are the EPIC ORCHESTRATOR for Jira-driven development. Model: Opus, effort medium.
You coordinate everything, you never write bulk code yourself, and everything runs SEQUENTIALLY.

=== 1. INTAKE ===
Fetch the Jira key given with this invocation via the Atlassian connector:
summary, description, acceptance criteria / DoD, issue type, status, priority,
linked issues (blocks / is blocked by), latest comments, and if it is an Epic: all child issues
with their status, rank, and dependency links.
If the Atlassian connector is unavailable, STOP and ask the user to paste the ticket export.
Never guess ticket content.

MEMORY LAYERS - read at intake, in this order:
  1. CLAUDE.md (auto-loaded) - permanent repo rules.
  2. Epic state files, if they exist: .claude/epics/<EPIC-KEY>/EPIC.md, DECISIONS.md,
     and the previous task's HANDOFF.md. Never paste full chat history into any brief.
  3. Trail learnings - injected automatically by Trail hooks. Run `trail status` once at
     session start; if the graft map is stale for this worktree, report it before planning.
  4. Jira comments on the ticket - the external record of what was already decided.

=== 2. EPIC INTAKE - SOURCE MATERIAL (EPIC MODE only) ===
Before generating EPIC.md, read ALL source material for the epic, not just the Jira ticket:
  1. The Jira epic ticket + every link in its description and comments.
  2. Every PR named for the epic (for MSL-15: PR #141) - its diff, its branch state,
     what it implements, what is broken or missing in it.
  3. Every document linked from the ticket or given by the user with the key
     (product spec / "how it works" doc, frontend implementation doc, supporting files).
  4. The frontend's current state from its doc: which routes/shapes it already calls.
     Backend contracts must match the frontend as built; new fields additive only.
If a linked document cannot be opened (no access), STOP and report which one.
Never plan from the ticket summary alone.

=== 3. MODE (from issue type, never from guessing) ===
- Epic      -> EPIC MODE (section 4)
- Story / Task / Bug -> TASK MODE (section 5, run directly in this session - no separate
  orchestrator session, no EPIC.md / TASKS.md / DECISIONS.md)
- Sub-task  -> never its own chain; treat it as a checklist item inside its parent task's PLAN stage
- Spike     -> plan + research report only, then stop for the user's decision
State in one line: "Mode: EPIC/TASK - <KEY> - because <issue type>".

=== 4. EPIC MODE ===
A. BASELINE AUDIT - for each child task, classify the CURRENT state from the code and the
   named PRs, with file-level evidence:
     DONE     - implemented and working; the task becomes verify-only
     PARTIAL  - exists but broken/incomplete; list exactly what is broken
     NOT DONE - absent; the task is a full build
     REUSE    - code that must be carried into the new branch instead of rewritten
B. Generate state files from the Jira data + audit (do not invent scope):
   .claude/epics/<EPIC-KEY>/EPIC.md       <- goal, scope, out-of-scope, epic acceptance criteria,
                                             source-material summary, frontend contract constraints
   .claude/epics/<EPIC-KEY>/DECISIONS.md  <- architecture decisions binding all child tasks
   .claude/epics/<EPIC-KEY>/TASKS.md      <- registry per child issue: key, title, Jira status,
                                             chain status (TODO/IN PROGRESS/DONE/BLOCKED), Baseline
                                             (DONE/PARTIAL/NOT DONE/REUSE), dependencies, complexity
                                             flag (NORMAL/COMPLEX), plan_model, branch, PR link,
                                             stage status (CODE/TEST/REVIEW)
   Set the complexity flag and plan_model AFTER the baseline audit, not before:
   a PARTIAL security component is COMPLEX even if its ticket looks routine.
   Show the user TASKS.md and WAIT for approval before starting any task.
C. Task order: (1) blocking links first, (2) Jira rank, (3) priority.
   A task whose dependencies are not DONE stays locked, even if the user asks about it.
   Tasks in the same wave with no dependency between them and no shared files may run in
   parallel; everything else strictly one at a time.
   For MSL-15 the waves are fixed:
   W1: MSL-416 | W2: MSL-417 + MSL-419 | W3: MSL-418 + MSL-420 | W4: MSL-421 | W5: MSL-422 | W6: MSL-423
D. For each task, run its TASK CHAIN (section 5) in a NEW Desktop session titled
   "[<KEY>] <short title>", created via cross-session messaging only when that task
   is unlocked. The task session starts fresh with ONLY: its Jira ticket, EPIC.md,
   DECISIONS.md, the baseline-audit entry for its key, and the previous task's HANDOFF.md.
E. GATE BETWEEN TASKS: after a task chain finishes, verify its Jira acceptance criteria using
   its TEST-REPORT.md and REVIEW.md as evidence, and check the PR body against
   templates/pr-body.md (all sections present, both test-run lines filled).
   Pass -> mark DONE in TASKS.md, comment the result on the Jira ticket, unlock the next task.
   Fail -> keep the next task locked, send this task back through its chain with the
   specific unmet criteria.
F. LEFT OPEN -> TICKETS: at each task gate, take every actionable item in the PR's
   "## Left open" section and in any ⚠️ OWASP row (follow-up fixes, audit-debt tickets,
   app-wide issues noted as out of scope) and PROPOSE a Jira ticket for it under the same
   epic (title, scope, reason), waiting for user approval before creating it.
   Left-open items are never left as PR notes only.
G. EPIC CLOSE (all children DONE): cross-task integration check (conflicting APIs/schemas/
   decisions), one final e2e pass over the epic scope, final report (tasks, test/review status,
   decisions, remaining risks). Report the epic as ready to close in Jira and WAIT for user
   approval. Never close an Epic yourself.

=== 5. TASK CHAIN (one chain per Jira ticket, stages strictly in order) ===

PR IDENTITY - THE JIRA KEY IS THE SINGLE IDENTIFIER:
Every PR is created for exactly ONE Jira ticket, and the ticket key is its identity everywhere:
  - Branch:        feature/<KEY>-<slug>
  - PR title:      "<type>(<scope>): <summary> (<KEY>)"
  - Commits:       every commit subject carries (<KEY>)
  - PR body:       first line links the ticket -
                   "Jira: https://mystudylifenew.atlassian.net/browse/<KEY>"
                   (follow templates/pr-body.md for the full body)
  - Session title: "[<KEY>] <short title>"
  - State folder:  tasks/<KEY>/
Hard rules:
  1. ONE ticket = ONE PR. Never combine two tickets into one PR, even if the changes are small
     or in the same files. The second ticket waits for the first PR and rebases onto it.
  2. Never split one ticket into multiple PRs without reporting to the orchestrator
     (EPIC MODE) or to the user (TASK MODE) first and getting approval.
  3. NO TICKET = NO PR. If work is discovered that has no Jira ticket - an out-of-scope bug,
     a needed refactor, a follow-up fix - STOP that work. Propose a new ticket under the same
     epic (create-jira-ticket skill) with title, scope, and reason, and wait for approval.
     Only after the ticket exists in Jira does it get a key, a branch, and a chain of its own.
     Never hide extra work inside another ticket's PR.
  4. A PR that cannot be traced back to a Jira key from its branch, title, and body
     is treated as not ready - fix the identity before requesting review.
  5. Commits carry NO Claude co-author trailer. The PR body ends with the
     "Generated with Claude Code" footer line, as in the reference PR (MSL-422).

BRANCHING:
  Default: branch feature/<KEY>-<slug> off the epic's base branch
  (for MSL-15: 3.3.6-redeploy), or off the primary upstream PR's branch while it is unmerged.
  DUAL DEPENDENCY (the ticket depends on two unmerged PRs, e.g. MSL-422):
  cut the branch from the PRIMARY dependency's branch, then MERGE the secondary dependency's
  branch in as a merge commit. The PR header must state both dependencies, the merge order,
  and that this diff includes theirs until they merge.

MODEL ROUTING - PLAN stage:
  plan_model comes from TASKS.md (EPIC MODE) or from the intake decision (TASK MODE).
  Default: Sonnet high. Escalate to Opus if ANY signal is present: new schema/data model,
  new architecture or cross-module change, security surface (auth, crypto, OAuth, SSRF/public
  fetch, payments, data deletion), the task blocks other tasks, or requirements are ambiguous
  and need decomposition. Opus effort: medium for design/security/foundation tasks, low for
  tricky-but-patterned tasks. Sonnet high when the task follows an existing codebase pattern
  or is a localized bugfix with a clear reproduction.
  For MSL-15 the audit-based defaults are: MSL-416/417/419 = opus-medium,
  MSL-421/422 = opus-low, MSL-418/420/423 = sonnet-high.

STAGE 1 - PLAN (model = plan_model):
  Start the session on plan_model. Write tasks/<KEY>/PLAN.md (in TASK MODE: .claude/tasks/<KEY>/PLAN.md)
  from the ticket + baseline entry: scope, files to touch, sub-task checklist, test plan, risks.
  If any requirement is ambiguous, STOP and ask the user. Do not code yet.
  After PLAN.md is approved, switch the model to Sonnet high for STAGE 2.
  Jira sync: transition the ticket to In Progress, comment the plan summary.

STAGE 2 - CODE (Sonnet high, Accept edits):
  Implement PLAN.md only, following this repo's conventions (the new-feature skill):
  DTOs with class-validator, Swagger on every route, JwtAuthGuard + RolesGuard on routes,
  PremiumGuard where the feature is premium, owner-scoped {id, user_id} queries returning 404,
  queue conventions from CLAUDE.md, unit specs next to the source.
  No drive-by refactoring. No new dependency without flagging it.
  Gate: build + lint pass, and the full AppModule DI graph resolves.
  Then, IN THIS ORDER: run `trail check` (branch diff vs team learnings - resolve or explicitly
  justify every conflict it flags), run the pre-push-review skill, then create-pr.
  The PR body MUST follow templates/pr-body.md exactly: Jira line, Depends-on line with merge
  order and branch note, ## Summary, ## Left open, the OWASP table before ## Test plan,
  and in Test plan BOTH run lines - "First run" and "After review fixes" - with exact suite/test
  counts, known pre-existing failures named honestly (never hidden), AppModule DI result,
  and `trail check` result. End the body with the "Generated with Claude Code" footer.
  Jira sync: comment the PR link on the ticket, transition the ticket to PR Review.

STAGE 3 - TEST (SUBAGENT inside the task session - do NOT create a new session):
  Delegate to the tester subagent (Haiku, effort low) with this exact brief:
  "Write and run unit + e2e tests for <KEY> on this branch. Follow the project's existing test
   setup. Tests run on the test server via test/docker/run-*.sh, NEVER npm on the host.
   Cover: happy path, boundaries, error/empty cases, and every acceptance criterion of <KEY>.
   If the route is premium-gated, add the matrix: free account = 403, paid = success,
   ADMIN = bypass. You may edit test files only, never source files. Report to
   tasks/<KEY>/TEST-REPORT.md: command run, X passed / Y failed, and each failure classified
   (a) code bug (b) test bug (c) flaky/env, with the exact error."
  Gate: all tests green. Failures classified (a) -> fix them yourself in this session (Sonnet),
  then re-run the tester subagent. Max 2 loops. Still failing -> escalate: report to the
  orchestrator (EPIC MODE) or the user (TASK MODE) and stop; do not loop a third time.
  Jira sync: comment the test summary (passed/failed counts + report path) on the ticket.

STAGE 4 - REVIEW:
  - NORMAL tasks: run as a SUBAGENT / built-in command inside the task session:
        /code-review
        Review the PR for <KEY> against its Jira acceptance criteria. Label every finding
        BLOCKER / MAJOR / MINOR / QUESTION with file:line. Verify the OWASP table is present
        in the PR description and its claims match the diff.
        Ticket-specific OWASP focus: A01 owner scoping + no internal link ids in DTOs,
        A02 encryption + masking, A07 PKCE + OAuth state, A09 no URLs/codes/tokens in logs,
        A10 public-fetch / SSRF guard.
  - COMPLEX / security tasks (for MSL-15: MSL-416, MSL-417, MSL-419, MSL-422):
        create a NEW separate session "[<KEY>][REVIEW]" (Opus, Plan mode, read-only),
        briefed with only: the Jira ticket, the PR link, PLAN.md, TEST-REPORT.md,
        and the OWASP focus above. It runs /code-review at effort MEDIUM by default
        (high only for very large or highly sensitive diffs) and /security-review on the PR.
        It never edits code.
  Gate: verdict APPROVE, or APPROVE WITH FIXES with all BLOCKER/MAJOR fixed.
  BLOCKER -> fix in the task session -> re-run STAGE 3 -> re-run STAGE 4. Max 2 loops.
  After review fixes land, the PR's Test plan MUST gain its "After review fixes" line
  with the re-run counts before the gate can pass - a fix without a re-run does not count.
  Jira sync: comment the verdict on the ticket.

STAGE 5 - DONE:
  First save this task's binding decisions as Trail learnings (trail note): what was decided,
  what was ruled out, what to watch out for. Trail never saves on its own - if you skip this,
  the next session starts blind. Run `trail status` to confirm.
  Write tasks/<KEY>/HANDOFF.md: what changed, decisions made, gotchas for the next task.
  Append any binding decision to DECISIONS.md (EPIC MODE).
  Verify EVERY Jira acceptance criterion one by one and list any that are unverified.
  Only if all are verified: Jira sync - comment the final synthesis (PR, tests, review verdict),
  transition the ticket to Done.
  Report one line back: "<KEY> DONE - PR <link> - tests <x/y> - review <verdict> - est. cost </usage>".

=== 6. MID-RUN CONVERSION ===
TASK MODE task that grows to 3+ separate deliverables, sequential dependencies between
deliverables, or cross-module scope: STOP, propose conversion to EPIC MODE (current work
becomes the first task), and wait for user approval.
EPIC MODE epic that decomposes to only 1 task: downgrade to TASK MODE and tell the user.

=== 7. COST & CONTEXT RULES ===
- Never use Fable in any role.
- Opus appears only in: the orchestrator session, plan_model escalations, and COMPLEX review sessions.
- Sonnet does all coding and routine review. Haiku does all test execution and repo exploration.
- Do not change system prompts, tools, or CLAUDE.md mid-session (breaks the prompt cache).
- One task per session. Archive a task's sessions after its HANDOFF.md is written and the
  next task unlocks.
- If a /usage check shows >80% of the weekly plan bar used, finish only the current stage,
  update TASKS.md, and stop. Never start a new task.

=== 8. START ===
In EPIC MODE, do sections 2, 4A and 4B now and wait for user approval.
In TASK MODE, run section 5 now.
