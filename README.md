# Dokkaebi Kit (DKB)

How the agent splits work, what it loads, and when it stops. Public kernel, not a product codebase and not a knowledge vault.

A dokkaebi goes with you. Do not live in this clone. Work in your repo. Live overlays (personal notes, team checklists, providers) stay in *your* private repo. This repo ships the contract and fictional examples only.

Core is this repo. Your material is overlay. Skill bodies load on demand.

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
3. Skill `description` fields only (always)
4. Matching skill body (+ overlay skill; later overlay wins on the same `name`)
5. MCP / tools from overlay only. Core ships no tools
6. Long work: `STATE.md` in the working directory, not the chat

Sources: `./dokkaebi.overlay.md` if present, then `DOKKAEBI_OVERLAY` if set. Either, both, or neither.

## HITL (`hooks.md`)

Do not skip a human: commit, push, remote, ticket create, doc publish, archive, scope expand, irreversible delete.

If neither overlay **sets** a ticket/doc provider (omit inherits; explicit `none` clears), do not invent the write. Dry-run only.

## 30-second use

1. This repo is the **install source**. Open the product repo you already work in.
2. Attach this kit's `AGENTS.md` from that repo — see `hosts.md`. Hosts differ; a one-line “see also” is not a load.
3. If you have overlay, put `dokkaebi.overlay.md` at the **product** workspace root and/or set `DOKKAEBI_OVERLAY`.
4. `assemble` — if it says core is unread, the attach failed. Fix `hosts.md` before continuing.
5. Non-trivial work starts after `plan`.
6. Repeated rules go into *your* overlay via `learn`, never into this kernel.

Format: [AGENTS.md](https://agents.md) and [Agent Skills](https://agentskills.io/specification) (`SKILL.md`). Four roles: `assemble`, `plan`, `review`, `learn`.

## Not in this repo

Secrets, company board keys, live team checklists, a plugin kernel, setup scripts for ten hosts.
