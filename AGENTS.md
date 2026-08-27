# Dokkaebi Kit

Not a product repo and not a knowledge vault. This is the public operating layer: how work is split, what is loaded, when to stop.

A dokkaebi goes with you. Do not live in this clone — work in your repo. Your overlay lives in your repo (or a private pack), not here.

`<kit>` is the directory that contains this file, not the product cwd.

## Load order

1. This file (always-on instructions).
2. Overlay instructions if discovered — apply workspace, then env; omit vs `none` as in `overlay.example.md`. Do not fork this file.
3. Skill `name` + `description` from the list below (always). If overlay **sets** `skills`, also `name` + `description` from each `SKILL.md` in that tree (resolve from the overlay file, not cwd). Host skill-path install is not required.
4. When a role matches, Read the body. Core: `<kit>/skills/<name>/SKILL.md`. Overlay skill on the same `name` wins — Read that body instead (overlay `skills/` tree, resolve from the overlay file, not the kit tree, not cwd). Overlay-only names are not under `<kit>/skills/`.
5. MCP / tools from the overlay only. Core ships no tools.
6. Long work: write `STATE.md` in the working directory. The next session reads that file, not the chat.

## Overlay discovery

Load each source that exists, in this order. This is a merge, not first-match. Per-key omit / `none` / value: `overlay.example.md`. Neither source may delete HITL in `hooks.md` or rewrite this load order.

1. Workspace `./dokkaebi.overlay.md` (team/private pack for that repo)
2. Env `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`) — personal, machine-local
3. Neither — core only

Older exclusive discovery (env *or* workspace) is gone; see Migration in `overlay.example.md`.

Attach this file from a host: `hosts.md`. HITL is `hooks.md` next to this file — Read it if unread. Do not skip gates.

## Skills

Core bodies live in `<kit>/skills/<name>/SKILL.md`. Overlay bodies resolve from the overlay file's `skills/` directory, not cwd.

- `assemble` — print what this turn loaded (core / overlay / suppress)
- `plan` — scope, success condition, gates
- `review` — review code or docs; overlay checklist wins if present
- `learn` — write a repeated pattern into the overlay only

If neither overlay **sets** a ticket or doc provider (omit is not a setting; explicit `none` means no provider), do not invent ticket or doc writes.
