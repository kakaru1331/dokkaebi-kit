# Hosts

This kit is markdown. It is not a plugin and it does not ship installers. Overlay stays in the **product** repo or in `DOKKAEBI_OVERLAY`.

Do not copy-fork this kernel's `AGENTS.md` into the product repo as a drifting duplicate. Point at it — but pointing is not the same on every host. After attach, run `assemble`. If `instructions` is `unread`, the kit is not loaded.

## Claude Code (inlines)

In the product repo, `CLAUDE.md`:

```markdown
@<path-to-kit>/AGENTS.md
```

The path is relative to `CLAUDE.md` (or absolute). Claude inlines the file. This is the only host attach that actually injects core without a tool call.

## Cursor and Codex (must Read)

These hosts read the **product** `AGENTS.md` natively. They do **not** `@import` and they do not load a file merely because it is mentioned.

Pick one:

1. **Product file is a symlink** to this kit's `AGENTS.md` (Windows: `mklink`; Unix: `ln -s`). Use only if that repo has no other always-on agent rules.
2. **Product `AGENTS.md` starts with a required Read** (not a “see also”):

```markdown
# This repo
<!-- build/test commands for humans and agents -->

# Dokkaebi Kit
Before any other tool call this session, Read `<path-to-kit>/AGENTS.md` and `<path-to-kit>/hooks.md` in full. Obey them as always-on instructions, including overlay discovery. If those files are unread, read them now; do not continue.
```

`<path-to-kit>` is a clone, submodule, or sibling directory of this kernel.

Optional Cursor-only: the same Read requirement as a User Rule if you want it on every project. That still depends on the model opening the file.

## Overlay

Discovery is defined in `AGENTS.md`. The workspace file must be **exactly** `./dokkaebi.overlay.md` at the product workspace root (not `./company/dokkaebi.overlay.md`). A directory of overlay files is only valid when `DOKKAEBI_OVERLAY` points at that directory.

- `./dokkaebi.overlay.md` — team or private pack. Commit it only in your repo.
- `DOKKAEBI_OVERLAY` — personal file or directory. Machine-local.

Do not open a PR to this public kernel with live ticket keys, doc spaces, or a real company checklist.
