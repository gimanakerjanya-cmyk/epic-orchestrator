# Adapter: OpenAI Codex (CLI / app)

- Install: native. Codex scans `.agents/skills/` (project) and the user-level
  skills directory - no copying needed.
- Entry file: `AGENTS.md` is read natively, from the project root down to the
  working directory. Put the repo's rules there.
- Tiers: A = strongest GPT-5 setting (high reasoning), B = GPT-5 medium,
  C = GPT-5 mini / fastest available. Map effort words to reasoning effort.
- Sessions/worktrees: run one Codex session per task in its own git worktree;
  helmsman dispatch is manual (open the sessions, paste the brief) or via
  separate checkouts. Supervision stays file-based (fleet/ + task folders),
  which is why the kit keeps all state on disk.
- No built-in review command is assumed: Stage 4 runs as a separate session
  given the review brief in the skill.
