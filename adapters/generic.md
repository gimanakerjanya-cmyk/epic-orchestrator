# Adapter: any other agent tool (OpenCode, Copilot, Goose, Roo, Kiro, ...)

- Most current tools adopt the Agent Skills standard (agentskills.io): find
  the folder your tool scans for skills (commonly `.agents/skills/`, Copilot
  uses `.github/skills/`, Kiro `.kiro/skills/`) and copy the two skill folders
  there, unchanged.
- If the tool has no skill support: open `epic-orchestrator/SKILL.md` (or
  `helmsman/SKILL.md`) and give its body to the agent as the session's
  instructions, with the `references/` files available in the working folder.
  The procedure is plain Markdown and loses nothing essential.
- Entry file: `AGENTS.md` is the shared instruction filename most tools read;
  where a tool wants its own name (GEMINI.md, CLAUDE.md), make that file a
  one-line import of AGENTS.md instead of a copy.
- Tiers: A = strongest reasoning model available, B = default coding model,
  C = fastest/cheapest model. Effort words map to the tool's reasoning setting
  where it exists.
- Everything stateful lives on disk (`.orchestrator/`, `fleet/`, task folders),
  so the kit works even when the tool has no subagents, no cross-session
  messaging, and no built-in review command - those stages simply run as
  separate sessions given the briefs in the skill.
