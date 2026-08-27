# Overlay contract

Overlay is optional material you keep **outside this public kernel**. It does not fork core `AGENTS.md`.

Discovery (both may exist). Apply workspace, then env. Per-key rules below. Neither source may delete HITL in `hooks.md` or rewrite core load order.

1. Workspace `./dokkaebi.overlay.md`
2. Env `DOKKAEBI_OVERLAY` (file, or directory that contains `dokkaebi.overlay.md`)
3. Neither — core only

Typical split: workspace file = team pack in *your* private repo; env = personal memory on one machine. This kernel ships neither.

Copy `examples/personal/` or `examples/company/` into **your** repo or env target so the overlay **file** is at a discovery path (see each example). Replace placeholders. Do not send a live pack as a PR here.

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

`memory.path` must be an absolute directory you already have (Windows `C:\Users\you\notes`, Unix `/home/you/notes`). Any folder shape is fine. Core does not require PARA or a named vault.

Relative paths (`skills`, `references.*`) resolve from the **directory that contains that overlay file**, not from the process cwd.

## Omit vs `none`

- **Omit** a key — this overlay does not touch it. Earlier overlay (or core default) stays.
- **`none`** (or empty) — this overlay **clears** that key. Later overlay wins, so env `providers.ticket: none` disables a workspace ticket provider.

Do not copy `none` onto keys you are not deciding. Personal overlays should omit `skills` / `mcp` / `providers` unless they intend to clear the team pack.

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

When both overlays exist, start from core, apply workspace, then env:

| Key | Omit | `none` | Value |
|---|---|---|---|
| `instructions` | keep earlier | clear extra overlay instructions | **append** after earlier instructions |
| `id` | keep earlier | clear | replace |
| `memory` | keep earlier | no memory | replace (env path wins if set) |
| `skills` | keep earlier | no extra skills | **union**; same skill `name` from later overlay replaces |
| `mcp` | keep earlier | no overlay MCP | **union**; same `name` from later overlay replaces |
| `references.*` | keep earlier | clear that reference | replace that key |
| `providers.ticket` / `doc` | keep earlier | no provider (dry-run / refuse writes) | replace, including explicit `none` |

HITL gates in `hooks.md` still apply; overlay may add gates only.

## Migration

Older discovery was exclusive: first existing source won (`DOKKAEBI_OVERLAY`, else workspace, else core). Env used as a full replacement ignored a workspace file.

Now both load. If you still want env to ignore team keys, keep using a complete env overlay — but **omit** keys you want to inherit, and only set `none` on keys you mean to clear. If you relied on “env set ⇒ workspace gone”, remove or rename `./dokkaebi.overlay.md` in that workspace.

## Examples

- Personal memory stub: `examples/personal/` — set `memory.path` only
- Company pack stub: `examples/company/` — checklist + `providers: none`; copy so the overlay file is at the discovery path
- Merge fixtures: `examples/merge/`
