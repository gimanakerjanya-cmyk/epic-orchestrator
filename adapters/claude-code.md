# Adapter: Claude Code (Desktop / CLI)

- Install: copy or symlink each skill folder from `.agents/skills/` into
  `.claude/skills/` (project) or `~/.claude/skills/` (personal). Claude Code also
  reads `.agents/skills/` in some setups - if yours lists the skills natively,
  skip the copy.
- Optional: copy `epic-orchestrator/references/tester-role.md` to
  `.claude/agents/tester.md` to get the tester as a native subagent.
- Invoke: `/epic-orchestrator <JIRA-KEY>` in an orchestrator/task session,
  `/helmsman` in one long-lived pinned session (Desktop sidebar).
- Tiers: A = Opus, B = Sonnet, C = Haiku. Effort maps to the effort picker.
- Built-ins this kit uses when present: `/code-review`, `/security-review`,
  `/usage` (the weekly-bar check), Plan mode, Desktop multi-session +
  cross-session messaging and the Worktree toggle for helmsman dispatch.
- Entry file: keep the repo's rules in `AGENTS.md` and give Claude Code a
  one-line `CLAUDE.md` containing `@AGENTS.md` (Claude Code reads AGENTS.md
  directly only when no CLAUDE.md exists).
