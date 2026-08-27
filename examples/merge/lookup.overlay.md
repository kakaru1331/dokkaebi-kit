# fixture — lookup (memory only; omit product-root keys)

```text
overlay:
  id: notes
  instructions: |
    Memory is read-only. Do not dump it.
  memory:
    path: C:\Users\you\notes
    mode: read-only
```
