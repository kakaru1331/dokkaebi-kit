# fixture — product-root (providers + extra skill + MCP)

```text
overlay:
  id: acme-pack
  instructions: |
    Use the overlay ticket provider when the user asks for a ticket write.
  skills: ./extra-skills
  mcp:
    - name: acme
  providers:
    ticket: acme-jira
    doc: none
```

`./extra-skills` is relative to this file's directory. The directory does not need to exist for reading this fixture.
