Jira: https://mystudylifenew.atlassian.net/browse/<KEY>

Depends on #<PR> (<what>) and #<PR> (<what>), and through them on #<...>. Merge after them.
<Branch note: cut from which branch; if a second dependency branch is merged in, say so here
and state that this diff includes theirs until they merge. Omit this block if no dependencies.>

## Summary
<What this ticket delivers. Behaviour per route/flow. Note contract changes explicitly:
routes and response shapes the frontend already calls stay unchanged; new fields additive only.>

## Left open
<Known limitations, harmless races, follow-up candidates. Every actionable item here is
proposed as its own Jira ticket at the task gate - it does not stay a PR note only.>

## OWASP Top 10 (2021) for this flow
| # | Category | Status |
|---|---|---|
| A01 | Broken Access Control | ✅/⚠️ <evidence: owner scoping, guard behaviour, e2e proof> |
| A02 | Cryptographic Failures | ✅/⚠️ <evidence> |
| A03 | Injection | ✅/⚠️ <evidence> |
| A04 | Insecure Design | ✅/⚠️ <evidence> |
| A05 | Security Misconfiguration | ✅/⚠️ <evidence> |
| A06 | Vulnerable Components | ⚠️ `npm audit --omit=dev`: <N findings (x critical, y high, z moderate), all already on the base branch / this PR adds no dependency> |
| A07 | Identification & Auth Failures | ✅/⚠️ <evidence> |
| A08 | Software & Data Integrity | ✅/⚠️ <evidence> |
| A09 | Logging & Monitoring | ✅/⚠️ <evidence: what is logged, and that tokens/codes/URLs never are> |
| A10 | SSRF | ✅/⚠️ <evidence> |

## Test plan
- [x] Unit specs: <list per service/spec file, what each covers>
- [x] e2e `test/<spec>.e2e-spec.ts`: <scenarios>
- [x] Code review: `/code-review <effort>` on <model> found <N> issues, all fixed in the second commit with unit tests: <one-line list>
- [x] First run, <where: local CI-like Docker stack / test server>: unit <a/b suites, N tests passed>. <Known pre-existing failures named honestly, e.g. "The one failing suite is `x.spec.ts`, which doesn't compile on the base branch (fixed upstream by #NNN)."> e2e <a/b suites, N passed, M skipped>. Full `AppModule` DI graph OK. `trail check`: no conflicts
- [x] After the review fixes (<where>): unit <a/b suites, N tests passed (same known failures)>; e2e <a/b suites, N passed, M skipped>; `AppModule` DI graph OK; `trail check`: no conflicts
- [ ] DEV: <post-merge verification steps on DEV, unchecked until actually done>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
