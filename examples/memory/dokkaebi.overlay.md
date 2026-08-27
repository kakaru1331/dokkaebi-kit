# dokkaebi overlay — memory.path stub (example)

A stub that only sets `memory.path`. Put this **file** at either discovery path: product-root `./dokkaebi.overlay.md` in the product cwd, or a path you set as `DOKKAEBI_OVERLAY`. Not a required personal layer. Do not walk `git` toplevel.

Do not PR a machine-specific path to this public kernel. Omit keys you are not deciding — do not set `skills` / `mcp` / `providers` to `none` or you will clear a product-root overlay (see `overlay.example.md`).

Dokkaebi Kit core is unchanged. This only points at notes you already have.

```text
overlay:
  id: memory-stub
  instructions: |
    Memory is a notes directory, read-only. Search and open only files relevant to this turn.
    Do not dump the notes tree. Do not treat it as the kit architecture.
  memory:
    path: <absolute-directory>
    mode: read-only
```

Replace `<absolute-directory>` with a real folder (`C:\Users\you\notes` or `/home/you/notes`). If neither overlay sets a ticket/doc provider, do not invent ticket or doc writes.
