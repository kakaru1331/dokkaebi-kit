---
name: review
description: Review code or docs against a checklist. Use for PRs, diffs, and draft documents. Overlay checklist wins if present.
---

# review

## Checklist source

1. Path in `references.review-checklist` from the merged overlay (lookup replaces product-root if lookup **sets** that key; lookup omit keeps product-root). Resolve the path from the overlay **file** that declared it, not from cwd. Lookup `none` clears the overlay checklist.
2. Else the default below

Do not merge an overlay checklist with the default below. Overlay wins so taste can be replaced without forking this skill.

## Default checklist (only if no overlay checklist)

- Correctness: does it do what the plan/success condition said?
- Scope: extra files or features not asked for?
- Secrets: credentials, tokens, internal URLs that should not ship?
- Reversibility: destructive steps without a gate?
- Tests or a stated reason they are absent

## Output

- Findings first, severity in plain language (block / should / nit)
- No rewrite of the whole artifact unless asked
- If a finding requires commit, ticket, or publish, stop at `hooks.md`
