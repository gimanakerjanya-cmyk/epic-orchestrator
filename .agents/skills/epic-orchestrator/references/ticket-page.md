# <KEY> - <Ticket title> - Ticket Page

The technical documentation for ONE ticket, generated when the ticket's chain
finishes (Stage 5) from its HANDOFF.md, TEST-REPORT.md, REVIEW.md, and PR.
Delivered as an artifact in the session and linked from the ticket's Jira
synthesis comment - NOT committed to the project repository. At epic close,
this page is a primary source for the epic artifact; where the two disagree,
the epic artifact (verified against all merged code) wins.

Status: epic <EPIC-KEY> - base branch <branch> - generated <date>

| | |
|---|---|
| Jira | <link> |
| PR | <link> - <in review / merged as sha> |
| Branch | `feature/<KEY>-<slug>` |
| On DEV | yes/no - <date or "not yet"> |
| Depends on | <keys + PRs> |

## Summary

<What this ticket delivers and why, in plain language: the problem from the
ticket, what now works that did not before, and the acceptance criteria it
satisfies - quoted or paraphrased from Jira, not invented.>

## Before / After

| Before | After |
|---|---|
| <previous behaviour, or "did not exist"> | <new behaviour> |

## Flow

<Mermaid diagram of this ticket's flow (flowchart / sequence / state, as fits),
plus the step-by-step narrative per actor. Only this ticket's slice - the full
cross-ticket flows live in the epic artifact.>

## API

Full spec for every endpoint this ticket added or changed - complete current
state, not just the delta, so the page reads standalone. The global envelope
and error_code contract are stated once in the epic artifact; repeat the parts
these endpoints rely on.

### <METHOD> <path>
- Guards: <guards; what free/non-premium accounts get>
- Rate limit: <limit/scope or "none">, plus silent limits
- Fields: <table - name, type, validation rules, notes (normalisation, masking)>
- Example request / response: <full JSON>
- Errors: <table - status, error_code, when>
- Idempotency & repeats: <double call / retry behaviour>
- Client guidance: <what the client does with each field and status>

## Business rules & simulations

The rules this ticket implements (its slice of the epic's BR table):

| # | Rule | Enforced where | On violation |
|---|---|---|---|
| BR-n | <plain-language rule> | <guard / service / job> | <error / status / behaviour> |

Each rule's simulation case, run against the real code in Stage 3:

| Case | Setup | Expected | Actual | Verdict |
|---|---|---|---|---|
| <case> | <initial state + concrete inputs> | <per the rule> | <real output> | Match / Differs |

<Permanent home of each case: spec file or Postman scenario, or EPHEMERAL.>

## Data & architecture

<New/changed tables, indexes, constraints, delete behaviour; transaction
boundaries and after-commit effects; locking order; structured log/audit
events added - and confirmation that no codes, tokens, emails, or secrets
are logged. "None" where a part does not apply.>

## Frontend impact

<Everything a frontend developer needs from this ticket, and nothing else:
contract changes (all additive), new fields and their meaning, the error
codes and status/lifecycle values the UI must handle and what each means on
screen, premium/lapse behaviour the UI will observe, and when it reaches DEV.
"None" only when there is truly no frontend-visible effect.>

## Test & review evidence

- Unit: <a/b suites, N tests> - first run and after review fixes, known
  pre-existing failures named
- E2E: <spec file, N scenarios, result>
- Code review: <effort/model, findings count, all fixed or listed below>
- OWASP rows for this ticket's flow: <the PR's table, or its verdict summary>
- DEV checklist items from the PR: <done / still open>

## Environment variables

<Variables this ticket added or changed: name, purpose, required, default,
where set. "None" if empty.>

## Deployment notes

<What a deployer must do for this ticket alone: migrations (+ down.sql),
backfills/one-time jobs, per-environment values, externals to create.
"None beyond the standard deploy" if empty.>

## Left open

<Items from the PR's Left open and this page's gaps, each with its proposed
follow-up ticket key or "proposed at the gate". Nothing actionable is left
as a bare note.>

---
Provenance: written from branch `feature/<KEY>-<slug>` at <commit> (<date>).
Sources: HANDOFF.md, TEST-REPORT.md, REVIEW.md, PR #<nnn>.
