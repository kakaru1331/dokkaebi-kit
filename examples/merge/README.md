# Merge fixtures

Contract cases for two overlays. Not a runner — walk them when changing `overlay.example.md`. Paths below are relative to this directory.

Assume apply order: workspace file, then env file. Core HITL unchanged.

## Inherit (omit)

- Workspace: `workspace.overlay.md` — team provider + extra skill name `team-review` + MCP `acme`
- Env: `env.overlay.md` — memory only; omits `skills` / `mcp` / `providers`
- Expected: memory from env; `providers.ticket` = `acme-jira`; extra skill `team-review` still present; MCP `acme` still present; env instructions appended

## Clear (explicit none)

- Same workspace
- Env: `env-clear.overlay.md` — `providers.ticket: none` and `skills: none`
- Expected: no ticket provider (refuse ticket writes); no extra overlay skills (core `assemble` / `plan` / `review` / `learn` remain); MCP `acme` still present because `mcp` was omitted; memory from env

If a personal overlay copied `skills: none` / `mcp: none` / `providers: none` from an old stub, it matches this clear case and wipes the team pack. That is why `examples/personal/` omits those keys.
