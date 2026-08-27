# dokkaebi overlay — company pack stub (example)

Put the overlay **file** at a discovery path. Do not leave it nested as `./company/dokkaebi.overlay.md` unless `DOKKAEBI_OVERLAY` points at that directory.

**Workspace pack:** copy `dokkaebi.overlay.md` to the product repo root as `./dokkaebi.overlay.md`, and copy `references/` next to it (`./references/review-checklist.md`).

**Env pack:** copy this whole directory somewhere private and set `DOKKAEBI_OVERLAY` to that directory.

Replace checklist text and provider names there. Do not put tokens here. Do not PR a live company pack to this public kernel.

Keys this stub does not decide (`memory`, `skills`, `mcp`) are omitted so a personal env overlay can still set them.

```text
overlay:
  id: company-stub
  instructions: |
    Use the overlay review checklist, not the core default.
    Ticket/doc providers are unset in this stub — dry-run only.
  references:
    review-checklist: ./references/review-checklist.md
  providers:
    ticket: none
    doc: none
```

`./references/review-checklist.md` is relative to this overlay file's directory.

To go live in *your* pack: set `providers.ticket` / `providers.doc` and list MCP servers. Secrets stay in the host.
