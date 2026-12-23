---
title: 03 What if…
status: published
tags:
  - talk
  - localfirst
---

# 03 What if…

- Tickets & test cases live as Markdown
- Next to the code — same disk, same repo
- Cursor / Claude write and link cases for you
- Manual ↔ automation links stay in one place

```mermaid
flowchart LR
  agent[AI agent]
  mcp[MCP bridge]
  subgraph closedApp [Closed software]
    forms[Click and form UI]
    db[(Vendor database)]
    forms --> db
  end
  subgraph repo [Your repo]
    md[Markdown tickets and cases]
    code[Code]
    md --- code
  end
  agent --> mcp
  mcp -->|"access hole"| closedApp
  agent -->|"direct access"| md
```

Closed software keeps tickets behind a form UI and a vendor database, so an AI agent needs an MCP bridge as an access hole. Markdown files sit on disk next to the code, so the same agent can read and write them directly.

## So I built Gitoza

Prev: [[wiki:W-TALK02|02 The pain]] · Next: [[wiki:W-TALK04|04 Meet Gitoza]]
