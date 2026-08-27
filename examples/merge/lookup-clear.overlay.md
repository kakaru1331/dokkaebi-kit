# fixture — lookup that clears product-root providers and skills

```text
overlay:
  id: notes
  instructions: |
    Memory is read-only. Do not dump it.
  memory:
    path: C:\Users\you\notes
    mode: read-only
  skills: none
  providers:
    ticket: none
    doc: none
```
