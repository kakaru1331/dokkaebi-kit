---
name: plan
description: State scope, success condition, and HITL gates before non-trivial work. Use when starting a feature, a share/demo, or any task that might commit, publish, or expand scope.
---

# plan

Short plan, then wait only if a gate is already in the way. Do not invent a session state machine.

## Output (keep under 15 lines)

1. **Scope** — what is in / out
2. **Success** — 1–3 checks the human can verify
3. **Gates** — which `hooks.md` items this work might hit
4. **Overlay** — product-root and/or lookup overlay you will use (checklist / provider / memory), or none

## Rules

- Non-trivial implementation does not start until this exists in the current turn (or the user already gave the same facts).
- If neither overlay sets a provider for a write the user asked for (omit inherits; `none` clears), say so here and plan a dry-run instead.
- Long work: say you will keep `STATE.md` in the working directory (done / decisions / next). Next session reads that file.
- Do not skip `hooks.md`.
