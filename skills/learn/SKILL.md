---
name: learn
description: Capture a repeated pattern into the overlay only, never into Dokkaebi Kit core. Use after the same procedure worked twice, or when the user says to remember a repo or machine-local convention.
---

# learn

Core stays thin. Durable taste lives in the overlay.

## One write rule

Overlay keys live in a **single** fenced `overlay:` block in the target overlay file. That file is `./dokkaebi.overlay.md`, or the file `DOKKAEBI_OVERLAY` points at (or `dokkaebi.overlay.md` inside that directory). Edit that block. Do not append a second YAML dump. Do not patch core `AGENTS.md`.

Omit a key to inherit; set `none` to clear. A lookup overlay must not set `skills` / `mcp` / `providers` to `none` unless it intends to clear the product-root overlay.

Pattern files (a skill tree, a checklist) live beside the overlay file. Point at them from that same `overlay:` block. One pattern per file. Relative paths resolve from that overlay file's directory.

## Where to write

Decide the target from **where the pattern should live**, not from overlay types (there is only one schema).

1. Neither overlay exists — ask whether to create `./dokkaebi.overlay.md` or refuse. Do not patch `AGENTS.md`.
2. Pattern should travel with the product repo — write to `./dokkaebi.overlay.md`. If that file does not exist, ask; do not put repo conventions only in `DOKKAEBI_OVERLAY`.
3. Pattern is machine-local (a notes path, one-laptop taste) — write to `DOKKAEBI_OVERLAY` if set. If it is not set, ask whether to set it or write to the product-root file.
4. Unsure — ask.

Never add field maps, notes dumps, or checklists to this kit's core skills. Never PR a live overlay into this public kernel.

## What to capture

- Decision, constraint, failure cause — not a link dump
- `so_what` in one line
- When to trigger (so a future `description` can find it)

## What not to capture

Secrets, issue keys as examples if they are real, one-off chat recap.

## After writing

Point at the file. Do not also duplicate it into core `AGENTS.md`.
