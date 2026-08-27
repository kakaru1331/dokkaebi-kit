# dokkaebi overlay — shareable stub (example)

A stub with a review checklist and `providers: none` (dry-run). Copy the overlay **file** to product-root: `./dokkaebi.overlay.md` in the product cwd. A pair, a team, one repo, or a company pack can use this shape — that is audience, not a kit tier.

Do not leave the file nested as `./shareable/dokkaebi.overlay.md` unless `DOKKAEBI_OVERLAY` points at that directory. Product-root discovery is exactly `./dokkaebi.overlay.md`. Do not walk `git` toplevel.

**Product-root (intended):** copy `dokkaebi.overlay.md` to the product cwd as `./dokkaebi.overlay.md`, and copy `references/` next to it (`./references/review-checklist.md`).

**Lookup:** only if this is your only overlay, or you mean to **clear** a product-root ticket/doc provider. `providers: none` on lookup is a clear, not a dry-run default.

Replace checklist text and provider names there. Do not put tokens here. Do not PR a live pack to this public kernel.

Keys this stub does not decide (`memory`, `skills`, `mcp`) are omitted so a later lookup overlay can still set them.

```text
overlay:
  id: shareable-stub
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

To go live in *your* overlay: set `providers.ticket` / `providers.doc` and list MCP servers. Secrets stay in the host.
