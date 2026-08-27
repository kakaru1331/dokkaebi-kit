---
name: learn
description: Capture a repeated pattern into the overlay only, never into Dokkaebi Kit core. Use after the same procedure worked twice, or when the user says to remember a team/personal convention.
---

# learn

Core stays thin. Durable taste lives in the overlay.

## Where to write

Decide the target from the **kind of pattern**, not from whichever overlay happens to exist first.

1. Neither overlay exists — ask whether to create `./dokkaebi.overlay.md` or refuse. Do not patch `AGENTS.md`.
2. Team / repo convention — write to `./dokkaebi.overlay.md`. If that file does not exist, ask; do not put team rules in `DOKKAEBI_OVERLAY`.
3. Personal taste — write to `DOKKAEBI_OVERLAY` if set. If it is not set, ask whether to set it or write to the workspace file.
4. Unsure — ask.

Prefer overlay `skills/` or `references/`. One pattern per file. Relative paths resolve from that overlay file's directory.

Never add team field maps, notes dumps, or checklists to this kit's core skills. Never PR a live overlay into this public kernel.

## What to capture

- Decision, constraint, failure cause — not a link dump
- `so_what` in one line
- When to trigger (so a future `description` can find it)

## What not to capture

Secrets, issue keys as examples if they are real, one-off chat recap.

## After writing

Point at the file. Do not also duplicate it into core `AGENTS.md`.
