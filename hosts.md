# Hosts

This kit is markdown. It is not a plugin and it does not ship installers. Overlay stays in the **product** repo or in `DOKKAEBI_OVERLAY`.

Do not copy-fork this kernel's `AGENTS.md` into the product repo as a drifting duplicate. Point at it — but pointing is not the same on every host. A one-line “see also” is not a load.

## First success

In the **product** repo (not this clone):

1. Attach per this file.
2. Run `assemble`. If it prints `instructions: unread`, fail closed — the kit is not loaded. Fix attach before any other work.
3. Run `review` on a diff. Read `<path-to-kit>/skills/review/SKILL.md` unless an overlay `review` exists — then Read that overlay body (overlay file's `skills/` tree, not the kit tree, not cwd).

Stop at commit per `hooks.md`.

## Claude Code (inlines)

In the product repo, `CLAUDE.md`:

```markdown
@<path-to-kit>/AGENTS.md
```

The path is relative to `CLAUDE.md` (or absolute). Claude inlines the file. This is the only host attach that actually injects core without a tool call.

Inlined `AGENTS.md` is not the skill bodies and not HITL. If `hooks.md` is unread, Read it. When a core role matches, Read `<path-to-kit>/skills/<name>/SKILL.md`. Overlay skill on the same name: Read the overlay body, not the kit tree.

## Cursor and Codex (must Read)

These hosts read the **product** `AGENTS.md` natively. They do **not** `@import` and they do not load a file merely because it is mentioned.

Pick one:

1. **Product file is a symlink** to this kit's `AGENTS.md` (Windows: `mklink`; Unix: `ln -s`). Use only if that repo has no other always-on agent rules. The symlink is this file only — still Read `hooks.md` and matching **core** skill bodies from the kit tree. Overlay same-name bodies come from the overlay file's `skills/` tree.
2. **Product `AGENTS.md` starts with a required Read** (not a “see also”):

```markdown
# This repo
<!-- build/test commands for humans and agents -->

# Dokkaebi Kit
Before any other tool call this session, Read `<path-to-kit>/AGENTS.md` and `<path-to-kit>/hooks.md` in full. Obey them as always-on instructions, including overlay discovery. If those files are unread, read them now; do not continue. If a core role matches (`assemble`, `plan`, `review`, `learn`), Read `<path-to-kit>/skills/<name>/SKILL.md`. If an overlay skill on the same name exists, Read that overlay body instead (path from the overlay file's `skills/` tree, not cwd, not the kit tree). Overlay-only names are not under `<path-to-kit>/skills/`.
```

`<path-to-kit>` is a clone, submodule, or sibling directory of this kernel.

Optional Cursor-only: the same Read requirement as a User Rule if you want it on every project. That still depends on the model opening the file.

## Optional: host skill catalog

You may copy or symlink `<path-to-kit>/skills/<name>` into a host skill directory so name + description appear in that host's picker. Not required. Default load is the Read above. Do not add a setup script.

## Overlay

Discovery is defined in `AGENTS.md`. Product-root is **exactly** `./dokkaebi.overlay.md` in the product cwd (not `./shareable/dokkaebi.overlay.md`, and not a `git` toplevel walk). A directory of overlay files is only valid when `DOKKAEBI_OVERLAY` points at that directory.

- `./dokkaebi.overlay.md` — product-root file. Commit it in your repo only if that repo should carry it.
- `DOKKAEBI_OVERLAY` — lookup. A file, or a directory that contains `dokkaebi.overlay.md`.

Do not open a PR to this public kernel with live ticket keys, doc spaces, or a real checklist.
