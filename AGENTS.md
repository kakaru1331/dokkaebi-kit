# Dokkaebi Kit

Not a product repo and not a knowledge vault. This is the public operating layer: how work is split, what is loaded, when to stop.

A dokkaebi goes with you. Do not live in this clone — work in your repo. Your overlay lives at `./dokkaebi.overlay.md` in the product cwd and/or at `DOKKAEBI_OVERLAY`, not here.

`<kit>` is the directory that contains this file, not the product cwd.

## Load order

1. This file (always-on instructions).
2. Overlay instructions if discovered — apply product-root, then lookup; omit vs `none` as in `overlay.example.md`. Do not fork this file.
3. Skill `name` + `description` from the list below (always). If overlay **sets** `skills`, also `name` + `description` from each `SKILL.md` in that tree (resolve from the overlay file, not cwd). Host skill-path install is not required.
4. When a role matches, Read the body. Core: `<kit>/skills/<name>/SKILL.md`. Overlay skill on the same `name` wins — Read that body instead (overlay `skills/` tree, resolve from the overlay file, not the kit tree, not cwd). Overlay-only names are not under `<kit>/skills/`.
5. MCP / tools from the overlay only. Core ships no tools.
6. Long work: write `STATE.md` in the working directory. The next session reads that file, not the chat.

## Overlay discovery

Load each source that exists, in this order. This is a merge, not first-match. Per-key omit / `none` / value: `overlay.example.md`. Neither source may delete HITL in `hooks.md` or rewrite this load order.

1. Product-root `./dokkaebi.overlay.md` (product cwd — the repo you work in, not a directory to live in). Do not walk `git` toplevel.
2. Lookup `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`)
3. Neither — core only

Older exclusive discovery (one source only) is gone; see Migration in `overlay.example.md`.

Attach this file from a host: `hosts.md`. HITL is `hooks.md` next to this file — Read it if unread. Do not skip gates.

## Skills

Core bodies live in `<kit>/skills/<name>/SKILL.md`. Overlay bodies resolve from the overlay file's `skills/` directory, not cwd.

- `assemble` — print what this turn loaded (core / overlay / suppress)
- `plan` — scope, success condition, gates
- `review` — review code or docs; overlay checklist wins if present
- `learn` — write a repeated pattern into the overlay only

If neither overlay **sets** a ticket or doc provider (omit is not a setting; explicit `none` means no provider), do not invent ticket or doc writes.
