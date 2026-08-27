# Review checklist (company stub)

Replace this file in a private overlay. `review` loads this instead of the core default when the overlay points here.

## Block

- Behavior does not match the stated success condition
- Secrets, tokens, or credentials in the diff
- Destructive action with no HITL (commit/push/ticket/doc publish)

## Should

- Tests or a recorded reason they are missing
- No extra scope beyond the plan
- Error paths for external calls (timeout, 4xx/5xx)

## Nit

- Naming that will confuse the next reviewer
- Comments that restate the code

Team-specific items go below this line (workflow, style nits, service names). Keep them in your private overlay, not in Dokkaebi Kit core.
