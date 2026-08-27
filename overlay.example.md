# Overlay contract

Overlay is optional material you keep **outside this public kernel**. It does not fork core `AGENTS.md`.

Discovery (both may exist). Apply product-root, then lookup. Per-key rules below. Neither source may delete HITL in `hooks.md` or rewrite core load order.

1. Product-root `./dokkaebi.overlay.md` (product cwd; do not walk `git` toplevel)
2. Lookup `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`)
3. Neither — core only

One schema, two discovery sources. Either source may hold any overlay. Who you write for (pair, team, one repo, company pack, one machine) is audience, not a kit layer. This kernel ships no live overlay.

Copy `examples/memory/` or `examples/shareable/` so the overlay **file** is at a discovery path (see each example). Replace placeholders. Do not send a live pack as a PR here.

Worked merge cases: `examples/merge/`.

## Allowed keys

```text
overlay:
  id: <short name>
  instructions: <extra always-on bullets>
  memory:
    path: <absolute directory>
    mode: read-only
  skills: <directory of extra/replacement SKILL.md trees>
  references:
    review-checklist: <file>
  mcp:
    - name: <server>
      # no secrets here — host secret store
  providers:
    ticket: <name | none>
    doc: <name | none>
```

Keep these keys in **one** fenced `overlay:` block. Edit that block; do not append a second dump.

`memory.path` must be an absolute directory you already have (Windows `C:\Users\you\notes`, Unix `/home/you/notes`). Any folder shape is fine. Core does not require PARA or a named vault. It is not a kit layer.

Relative paths (`skills`, `references.*`) resolve from the **directory that contains that overlay file**, not from the process cwd.

## Omit vs `none`

- **Omit** a key — this overlay does not touch it. Earlier overlay (or core default) stays.
- **`none`** (or empty) — this overlay **clears** that key. Later overlay wins, so lookup `providers.ticket: none` disables a product-root ticket provider.

Do not copy `none` onto keys you are not deciding. The lookup overlay should omit `skills` / `mcp` / `providers` unless it intends to clear the product-root overlay.

## May set

- Extra or replacement skills (`SKILL.md` layout, [agentskills.io](https://agentskills.io/specification))
- Review checklist, ticket field map, doc space (references)
- MCP server names (not tokens)
- Memory path (read-only knowledge)

## Must not

- Rewrite core load order or delete HITL in `hooks.md`
- Commit secrets, credentials, or live issue keys **to this kernel**
- Require a specific notes layout

## Merge

When both overlays exist, start from core, apply product-root, then lookup:

| Key | Omit | `none` | Value |
|---|---|---|---|
| `instructions` | keep earlier | clear extra overlay instructions | **append** after earlier instructions |
| `id` | keep earlier | clear | replace |
| `memory` | keep earlier | no memory | replace (lookup path wins if set) |
| `skills` | keep earlier | no extra skills | **union**; same skill `name` from later overlay replaces |
| `mcp` | keep earlier | no overlay MCP | **union**; same `name` from later overlay replaces |
| `references.*` | keep earlier | clear that reference | replace that key |
| `providers.ticket` / `doc` | keep earlier | no provider (dry-run / refuse writes) | replace, including explicit `none` |

HITL gates in `hooks.md` still apply; overlay may add gates only.

## Migration

Spoken slots: **workspace** is now **product-root** (`./dokkaebi.overlay.md` in the product cwd). **env** as a slot name is now **lookup**. The variable `DOKKAEBI_OVERLAY` is unchanged. Discovery is still `./`, not a git-root walk. `assemble` keys: `overlay_workspace` → `overlay_product_root`, `overlay_env` → `overlay_lookup`. Example dirs: `examples/personal/` → `examples/memory/`, `examples/company/` → `examples/shareable/`.

Older discovery was exclusive: first existing source won (`DOKKAEBI_OVERLAY`, else product-root, else core). A lookup overlay used as a full replacement ignored a product-root file.

Now both load. If you still want lookup to ignore product-root keys, keep using a complete lookup overlay — but **omit** keys you want to inherit, and only set `none` on keys you mean to clear. If you relied on “lookup set ⇒ product-root gone”, remove or rename `./dokkaebi.overlay.md` in the product cwd.

## Examples

- Memory stub: `examples/memory/` — set `memory.path` only; either discovery path (omits `providers`)
- Shareable stub: `examples/shareable/` — checklist + `providers: none`; copy to product-root. As lookup, `none` clears a product-root provider
- Merge fixtures: `examples/merge/`
