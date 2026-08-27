---
name: assemble
description: Print the Dokkaebi Kit assembly for this turn (instructions, overlay, skills, tools, memory, suppress, gates). Use at session start, when overlay may have changed, or when the user asks what context is loaded.
---

# assemble

Show what the model should treat as loaded. Do not dump overlay or vault files.

## Discover overlay

Use `AGENTS.md` discovery order. Record each path that exists, or `none`.

1. Workspace `./dokkaebi.overlay.md`
2. Env `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`)

Merge with omit vs `none` as in `overlay.example.md`. Do not print overlay file contents.

## Core must actually be read

If you have not opened this kit's `AGENTS.md` this session (Claude `@import` counts as opened), do not claim it is loaded. Print `instructions: unread`, Read the kit `AGENTS.md` and `hooks.md`, then reprint the block.

## Print this block (plain text, not a table)

```text
assembly
  instructions: core AGENTS.md | unread
  overlay_workspace: <absolute path | none>
  overlay_env: <absolute path | none>
  skills_always: assemble, plan, review, learn[, overlay extras]
  on_demand: <skill bodies you actually opened | none>
  tools: <overlay MCP names | none>
  memory: <overlay memory path, read-only | none>
  suppress: full vault dump, inventing ticket/doc writes without provider
  gates: commit, push, remote, ticket, doc publish, archive, scope expand, irreversible delete
```

## Rules

- If an overlay exists, list only keys it sets (memory, extra skills, MCP, checklist) and which source won. Do not paste their contents.
- If both overlays set the same key, say env won. If env omitted a key, say workspace kept it. If env set `none`, say env cleared it.
- If notes in memory contradict this chat, say overlay or user message wins and name what you suppressed.
- Then continue the user's actual task. Do not stop after the block unless they only asked to assemble.
