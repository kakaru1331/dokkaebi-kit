# dokkaebi overlay — personal memory (example)

Copy **this file** to a path you will set as `DOKKAEBI_OVERLAY`, or to **your** product workspace as `./dokkaebi.overlay.md` if you have no team pack.

Do not PR a machine-specific path to this public kernel. Omit keys you are not deciding — do not set `skills` / `mcp` / `providers` to `none` or you will clear a team pack (see `overlay.example.md`).

Dokkaebi Kit core is unchanged. This only points at notes you already have.

```text
overlay:
  id: personal-notes
  instructions: |
    Memory is a personal notes directory, read-only. Search and open only files relevant to this turn.
    Do not dump the notes tree. Do not treat it as the kit architecture.
  memory:
    path: <absolute-directory>
    mode: read-only
```

Replace `<absolute-directory>` with a real folder (`C:\Users\you\notes` or `/home/you/notes`). If neither overlay sets a ticket/doc provider, do not invent Jira/Confluence writes.
