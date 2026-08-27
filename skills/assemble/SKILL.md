---
name: assemble
description: Print the Dokkaebi Kit assembly for this turn (instructions, overlay, skills, tools, memory, suppress, gates). Use at session start, when overlay may have changed, or when the user asks what context is loaded.
---

# assemble

Show what the model should treat as loaded. Do not dump overlay or vault files.

## Discover overlay

Use `AGENTS.md` discovery order. Record each path that exists, or `none`.

1. Product-root `./dokkaebi.overlay.md` in the product cwd. Do not walk `git` toplevel.
2. Lookup `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`)

Merge with omit vs `none` as in `overlay.example.md`. Do not print overlay file contents.

## Core must actually be read

If you have not opened this kit's `AGENTS.md` this session (Claude `@import` counts as opened), print `instructions: unread`. Do not continue the user's task. A one-shot Read is not a successful attach. Tell the human to fix attach per `hosts.md`, then rerun `assemble`.

## Skill bodies

Core roles: `<kit>/skills/<name>/SKILL.md` next to the kit `AGENTS.md`, not cwd. Overlay same-name or extras: the overlay file's `skills/` tree, not the kit tree. If overlay **sets** `skills`, take `name` + `description` from each `SKILL.md` there for `skills_always` (do not dump bodies). If a role matches and the winning body is unread, Read it. List which source you opened under `on_demand`.

## Print this block (plain text, not a table)

```text
assembly
  instructions: core AGENTS.md | unread
  overlay_product_root: <absolute path | none>
  overlay_lookup: <absolute path | none>
  skills_always: assemble, plan, review, learn[, overlay extras]
  on_demand: <skill bodies you actually opened | none>
  tools: <overlay MCP names | none>
  memory: <overlay memory path, read-only | none>
  suppress: full vault dump, inventing ticket/doc writes without provider
  gates: commit, push, remote, ticket, doc publish, archive, scope expand, irreversible delete
```

## Rules

- If an overlay exists, list only keys it sets (memory, extra skills, MCP, checklist) and which source won. Do not paste their contents.
- If both overlays set the same key, say lookup won. If lookup omitted a key, say product-root kept it. If lookup set `none`, say lookup cleared it.
- If notes in memory contradict this chat, say overlay or user message wins and name what you suppressed.
- Then continue the user's actual task, unless `instructions` is `unread` (fail closed). Do not stop after the block unless they only asked to assemble or attach is unread.
