# <EPIC-KEY> - <Epic title> - Close-out Artifact

Generated at epic close from EPIC.md, DECISIONS.md, all task HANDOFF.md files, and the
merged PRs. Everything below is verified against the merged code, not the original plans.
This document and its companion Postman files are delivered as artifacts in the
orchestrator session - they are NOT committed to the project repository.
Companion files: `<epic>-e2e.postman_collection.json`,
`<epic>-dev.postman_environment.json`.

Status: base branch <branch> - generated <date>

| Ticket | PR | Merged as | On DEV | Live | Links |
|---|---|---|---|---|---|
| <KEY> | <#nnn> | <merge commit sha> | yes/no | yes/no | <ticket page / PR / Jira> |

<One line per ticket. Anything not live is named here, never implied live elsewhere
in this document. Cross-ticket artifacts (journey tests, regression baselines) are
linked here too, on their own lines.>

## 1. Flow diagrams

One Mermaid diagram per user-facing flow, end to end (API routes, workers/queues,
external providers, premium/lapse branches). Use the diagram type that fits:
flowchart for branching flows, sequence diagram for multi-actor request flows,
state diagram for every status-bearing entity's lifecycle (its states, transitions,
and which route or job causes each one). Under each diagram, a step-by-step
narrative: for every step, the actor (app, browser, API/worker, provider), the call
or action, what it returns, and the business rules it applies - plus an "other
endings" list (cancel, expiry, failure, lapse) and what each ending cleans up.

```mermaid
flowchart TD
    A[<actor action>] --> B[<route / job>]
    B --> C{<decision, e.g. premium?>}
    C -->|yes| D[<result>]
    C -->|no| E[<error / status, e.g. 403 with the premium-required error code>]
```

<Repeat per flow. Name each diagram with its flow and the tickets that built it.>

## 2. What changes for users

The non-technical summary, for product and support: what users will see and do
differently, how this version differs from the previous behaviour (old flow vs new
flow), the lifetimes and limits users will actually notice, privacy behaviour
(what each side can see before agreeing, anti-enumeration behaviour), and known
limitations (e.g. languages, platforms, features deliberately not built yet).

## 3. Architecture & code map

- Where the code lives: <module/folder layout, mount point, versioning> and the key
  services/classes with their one-line responsibility, as a component diagram
  (Mermaid) plus a short list.
- Transaction boundaries: <what runs in one transaction; which side effects are
  deliberately after-commit (queues, events) and why; what a delivery failure
  can and cannot undo>
- Concurrency: <locking order, lock types, uniqueness guards, and the rule for
  external calls (never while a row lock is held, or the documented exception)>
- Shared rules: <guards every route runs, shared error format location, anything
  other features are expected to reuse>
- Observability: the structured log/audit event catalogue for this feature
  (event names a support engineer can filter on), the fields those events carry,
  and what must NEVER appear in logs (codes, tokens, emails, secrets) including
  the masking backstop, if any.

## 4. Data model

Every table/collection this epic added or changed, as a Mermaid ER diagram plus
notes: notable columns (encryption/hashing of stored secrets, status enums),
indexes and why they exist, unique and CHECK constraints (including hand-written
partial indexes), on-delete behaviour (cascade / set null), and any status that
is computed on read rather than stored.

## 5. API documentation

One subsection per endpoint added or changed by this epic. Before the endpoints,
document the global response envelope once: the success wrapper shape, the error
shape, the stable `error_code` contract (clients branch on `error_code`, never on
the localised `message`), and any global headers (e.g. `Retry-After` on 429).
Also point to where the same spec lives in Swagger (path and tags), when it exists.

### <METHOD> <path> (<KEY>)
- Guards: <JwtAuthGuard / RolesGuard(roles) / the premium-entitlement guard - free accounts get 403 with the premium-required error code>
- Rate limit: <limit and scope, or "none"> - plus any silent limits (accepted but ignored)
- Body/query fields: table with type, validation rules (required, max length, enum
  values), and notes (normalisation, masking, storage behaviour)
- Example request and example response: <full JSON, real shapes>
- Response <200>: <shape>
- Errors: table of status + `error_code` + when it occurs - codes spelled exactly
  as the code returns them, consistent across every endpoint in this document
- Notes: <lifecycle/status values this route can return, side effects, jobs it enqueues,
  and what the client should do with each field>
- Idempotency & repeats: <what a double call / double tap / retry does - same resource
  returned, safe no-op, or error - spelled out, never assumed>
- Data lifecycle: <where the data lives, TTL/retention, and every deletion trigger>
- Delta: <fields and behaviours NEW or CHANGED by this epic are marked with their
  ticket key inline, e.g. "New in PROJ-401", so a reader of the previous version
  sees exactly what moved>

### Error code catalogue

Every `error_code` this epic can return, in one table (status, code, meaning) -
the single list clients branch on. It must match the per-endpoint tables above
exactly; a code that appears in one place but not the other is a defect in
this document.

### Notifications & async side effects

Every email, push, webhook effect, and scheduled job this epic produces.

| Item | Trigger / sent at | Skipped when | Template / payload | Delivery mechanics | Cleanup |
|---|---|---|---|---|---|
| <email / push / job> | <event or time rule, e.g. expiresAt - 48h> | <conditions checked before sending> | <template name + model fields> | <retries + backoff, dedupe/job id rule, re-checks before sending> | <what is deleted afterwards, and when> |

## 6. Business rules

Every rule this epic's code enforces, compiled from the tickets' acceptance criteria,
the product documents, the decision log, and the tasks' HANDOFF files. A rule with no
test coverage is marked UNCOVERED - it is never silently omitted.

| # | Rule | Applies to | Enforced where | On violation | Source | Covered by |
|---|---|---|---|---|---|---|
| BR-1 | <plain-language rule, e.g. "Only premium accounts can connect, preview, import, or sync; free accounts receive 403 with the premium-required error code"> | <flow / endpoints> | <guard / service / job> | <error code, status transition, purge/keep behaviour> | <ticket / doc / decision #> | <unit spec / e2e spec / Postman folder, or UNCOVERED> |

## 7. Case simulations

Every significant case, simulated against the REAL code - never hand-computed.
One simulation per business rule, schedule/flow variant, and known edge case:
the setup (initial state and concrete input values), the code path it ran through
(service/function/spec harness, with the environment, period, and timezone where
those matter), the expected outcome (from the rule or the product agreement), the
actual outcome (the system's real output), and a verdict. Where the case has a
client-visible result, the exact UI label/text it produces is shown too.

| Case | Setup | Expected | Actual | Verdict |
|---|---|---|---|---|
| <case name, linked to its BR-n / flow> | <initial state + concrete inputs> | <per the rule> | <real output> | Match / Differs |

Findings, one per simulation that taught something, badged:
**Match** (behaviour confirmed) - **Rule** (a rule the case pinned down) -
**Edge** (a boundary behaviour worth knowing) - **Differs** (expected != actual:
fixed before close, or proposed as a ticket at the gate - never documented
as-is in silence).

Each simulation names its permanent home - the spec or Postman scenario that
keeps running it after this epic closes (listed in section 8). A simulation
with no permanent home is marked EPHEMERAL and stated as such.

## 8. Test evidence

The epic's testing, summarised from every PR's Test plan and the final e2e pass.
Per task: <KEY> - unit <a/b suites, N tests> - e2e <spec file, N scenarios> -
first run vs after-review-fixes counts, with any known pre-existing failures named.
Epic level: the final cross-flow e2e scenarios and their result, the DEV verification
outcome, and every UNCOVERED business rule from section 6 repeated here as test debt.
The permanent homes of the section 7 simulations are listed here too (spec file or
Postman scenario per case).
Regression protection: <the baseline/guard that keeps the PREVIOUS version's
behaviour intact (baseline e2e, contract checks), where it runs, and its result -
or "none" stated plainly>.

## 9. Decisions

| # | Decision | Reason | Ticket |
|---|---|---|---|
| 1 | <what was decided> | <why, and what was ruled out> | <KEY> |

<The full DECISIONS.md log for this epic, in order.>

## 10. Environment variables

Every variable added or changed by this epic, across all tasks. State where the
variables are read (config file/service) and how invalid values behave
(rejected at boot, checked on use, or fall back to the default).

| Variable | Purpose | Required | Default | Set where |
|---|---|---|---|---|
| <NAME> | <what it controls> | yes/no | <default or -> | <.env / secret manager / CI> |

## 11. Deployment steps

Ordered runbook. Do not reorder: later steps depend on earlier ones.

1. **Before deploy**
   - [ ] Set env vars: <list from section 10 marked required, with the per-environment
         values that differ (e.g. proxy hop counts) spelled out per environment>
   - [ ] Merge order: <PR numbers in dependency order>
   - [ ] Create per-environment externals: <email templates, provider config, etc.>
2. **Migrations & data**
   - [ ] <migration name> (<KEY>) - up: <what it does> - rollback: <down.sql / how>
   - [ ] <backfill or one-time job> - how it is triggered, how to tell it finished,
         what it logs, idempotency notes
3. **Services & workers**
   - [ ] <queue/worker/config changes per task, from the HANDOFF deployment notes>
4. **DEV verification** (from the PRs' DEV checklist items)
   - [ ] <check, expected result>
   - [ ] Run the Postman e2e collection against DEV - all flows green
5. **Rollback**
   - <Per risky step: how to revert, what state is safe to leave, what is not reversible>

## 12. Postman e2e flows

Import the two companion artifact files (collection + environment) into Postman.
Set the environment's secret variables locally (they ship empty). Run the folders in
order - each folder is one full flow from section 1, with test scripts asserting
status codes and key response fields.

Flows not expressible in Postman (e.g. signed webhooks): <list, why, and how each is
verified instead - the observable result via API or the DEV check above>.

## 13. Open items & risks

Everything known but not done at close: unfinished verifications, unconfirmed
per-environment values, infra risks, and messages other teams still need.

| Item | Owner | Status |
|---|---|---|
| <item, specific enough to act on> | <team / person> | <open / to confirm / risk> |

---
Provenance: written from the code on `<branch>` at `<commit>` (<date>).
Sources: <source folders, worker folders, migration folders, e2e spec files>.
