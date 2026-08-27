# Merge fixtures

Contract cases for two overlays. Not a runner — walk them when changing `overlay.example.md`. Paths below are relative to this directory.

Assume apply order: product-root file, then lookup file. Core HITL unchanged.

## Inherit (omit)

- Product-root: `product-root.overlay.md` — ticket provider + extra skill name `extra-review` + MCP `acme`
- Lookup: `lookup.overlay.md` — memory only; omits `skills` / `mcp` / `providers`
- Expected: memory from lookup; `providers.ticket` = `acme-jira`; extra skill `extra-review` still present; MCP `acme` still present; lookup instructions appended

## Clear (explicit none)

- Same product-root
- Lookup: `lookup-clear.overlay.md` — `providers.ticket: none` and `skills: none`
- Expected: no ticket provider (refuse ticket writes); no extra overlay skills (core `assemble` / `plan` / `review` / `learn` remain); MCP `acme` still present because `mcp` was omitted; memory from lookup

If a lookup overlay copied `skills: none` / `mcp: none` / `providers: none` from an old stub, it matches this clear case and wipes the product-root overlay. That is why `examples/memory/` omits those keys, and why `examples/shareable/` (which sets `providers: none`) is a product-root copy, not a lookup overlay to stack.
