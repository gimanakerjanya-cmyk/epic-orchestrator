# Adapter: Gemini CLI

- Install: Gemini CLI adopts the Agent Skills standard through extensions -
  package each skill folder under an extension's `skills/` directory, or place
  the folders where your Gemini setup scans for skills.
- Entry file: Gemini reads `GEMINI.md` by default. Either add `AGENTS.md` to
  `context.fileName`, or put `@./AGENTS.md` in `GEMINI.md`, so the shared repo
  rules load.
- Tiers: A = Gemini Pro (highest thinking), B = Gemini Pro (standard),
  C = Gemini Flash.
- Sessions/worktrees: one session per task in its own git worktree; helmsman
  dispatch is manual or scripted. All state is on disk (fleet/ + task folders)
  so nothing depends on cross-session features.
