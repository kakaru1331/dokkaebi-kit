# fixture — workspace team pack

```text
overlay:
  id: team
  instructions: |
    Use the team ticket provider when the user asks for a ticket write.
  skills: ./team-skills
  mcp:
    - name: acme
  providers:
    ticket: acme-jira
    doc: none
```

`./team-skills` is relative to this file's directory. The directory does not need to exist for reading this fixture.
