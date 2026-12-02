# Adapter: Cursor

- Install: Cursor adopts the Agent Skills standard and reads `.cursor/skills/`;
  copy or symlink each skill folder from `.agents/skills/` there (or keep them
  in `.agents/skills/` if your Cursor version scans it).
- Entry file: `AGENTS.md` at the repo root is read natively. Do not put these
  skills in `.cursor/rules/` - plain `.md` files there are ignored by the rules
  system (project rules need the `.mdc` format).
- Tiers: A = the strongest model your plan offers, B = the default coding
  model, C = the fastest/cheapest model.
- Sessions/worktrees: one chat/agent session per task in its own git worktree;
  helmsman supervision stays file-based.
