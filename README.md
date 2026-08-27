# Dokkaebi Kit (DKB)

How the agent splits work, what it loads, and when it stops. Public kernel, not a product codebase and not a knowledge vault.

A dokkaebi goes with you. Do not live in this clone. Work in your repo. Live overlays (personal notes, team checklists, providers) stay in *your* private repo. This repo ships the contract and fictional examples only.

Core is this repo. Your material is overlay. Skill bodies live next to this kit's `AGENTS.md` and load on demand — no installer. `<kit>` is the directory that contains this kit's `AGENTS.md`, not the product cwd.

## Core vs overlay

| | Core (this public repo) | Overlay (yours, elsewhere) |
|---|---|---|
| Whose | Shared operating rules | Personal notes or a private team pack |
| Examples | Load order, HITL, `plan` / `review` | Notes path, ticket fields, review checklist, MCP |
| Change | Do not fork | `dokkaebi.overlay.md` in your workspace and/or `DOKKAEBI_OVERLAY` |

`examples/personal/` and `examples/company/` are stubs to copy. They are not packs to run. Do not PR live board keys or a real company checklist here. Merge behavior: `examples/merge/`.

## Load order

1. `AGENTS.md` (always-on)
2. Overlays, if present — apply workspace, then env (merge, not first-match). Omit vs `none`: `overlay.example.md`
3. Skill `name` + `description` from `AGENTS.md` (always), plus overlay `skills/` frontmatter if overlay **sets** `skills`. Host skill-path install is not required
4. Matching body: core from `<kit>/skills/<name>/SKILL.md`. Overlay same-name wins (overlay `skills/` tree, not the kit tree, not cwd)
5. MCP / tools from overlay only. Core ships no tools
6. Long work: `STATE.md` in the working directory, not the chat

Sources: `./dokkaebi.overlay.md` if present, then `DOKKAEBI_OVERLAY` if set. Either, both, or neither.

## HITL (`hooks.md`)

Do not skip a human: commit, push, remote, ticket create, doc publish, archive, scope expand, irreversible delete.

If neither overlay **sets** a ticket/doc provider (omit inherits; explicit `none` clears), do not invent the write. Dry-run only.

## First success (product repo)

1. Attach this kit from the product repo you already work in — `hosts.md`. A one-line “see also” is not a load.
2. `assemble` — if it prints `instructions: unread`, fail closed and fix attach.
3. `review` a diff — Read `<kit>/skills/review/SKILL.md` unless overlay `review` exists (then that overlay body).
4. Stop at commit per `hooks.md`. Repeated rules go into *your* overlay via `learn`, never into this kernel.

Format: [AGENTS.md](https://agents.md) and [Agent Skills](https://agentskills.io/specification) (`SKILL.md`). Four roles: `assemble`, `plan`, `review`, `learn`. License: [MIT](LICENSE).

## Not in this repo

Secrets, company board keys, live team checklists, a plugin kernel, setup scripts for ten hosts.
