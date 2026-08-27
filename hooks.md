# Hooks (HITL)

Deterministic gates. Do not treat these as optional style. Overlay may add gates. Overlay must not remove these.

## Stop and ask before

- git commit
- git push / force push
- creating or changing a remote
- creating or updating a ticket
- publishing docs
- project archive / close
- expanding scope into a new slice
- irreversible delete

## Allowed without asking

- Read, search, plan
- Draft files in the working directory (including overlay drafts and `STATE.md`)
- Run tests / local commands that do not publish
- Load a skill body when the description matches (core: kit `skills/` next to `AGENTS.md`; overlay same-name: overlay `skills/` tree, not cwd)

## Ticket and doc writes

If neither overlay **sets** a provider, refuse the write. Omit means inherit; explicit `none` means no provider. Do not guess project keys, spaces, or field maps.

Prefer dry-run / draft output the human can paste, then wait.

## Plan gate

Do not start a non-trivial implementation until `plan` has stated: scope, success condition, and which gates will fire. Trivial = a few lines the user already specified.
