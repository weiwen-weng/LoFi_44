---
title: 06 Sync workflow
status: published
tags:
  - talk
  - localfirst
---

# 06 Sync workflow

```mermaid
flowchart TD
  start[On gitoza branch]
  sync[User hits Sync]
  rebase[Rebase onto origin/gitoza]
  conflict{Conflicts?}
  ui[Conflict UI resolve]
  commit[Commit local changes]
  push[Push to origin/gitoza]
  done[Synced]
  start --> sync --> rebase --> conflict
  conflict -->|yes| ui --> commit
  conflict -->|no| commit
  commit --> push --> done
```

*Git versions; Sync rebases then pushes; UI absorbs the scary part.*

Prev: [[wiki:W-TALK05|05 Built for teams]] · Next: [[wiki:W-TALK07|07 Why Markdown wins]]
