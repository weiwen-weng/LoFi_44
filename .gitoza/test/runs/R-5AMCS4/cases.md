---
cases:
- file_path: .gitoza/test/cases/handbook.gitoza.test/auth/hb-auth-regression-001.md
  case_id: hb-auth-regression-001
  title: Auth regression — session refresh
  priority: high
  tags:
  - handbook
  - auth
  - regression
  requirement_ids:
  - GITO-AUTH02
  - GITO-BUG001
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/auth/hb-verify-login.md
  case_id: hb-verify-login
  title: Verify login error message
  priority: high
  tags:
  - handbook
  - auth
  requirement_ids:
  - GITO-BUG001
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
  comments:
  - author: Gitoza Tester
    text: test run result1
    timestamp: 2026-12-08T20:44:42.051187+00:00
  - author: Gitoza Tester
    text: rest run result 2
    timestamp: 2026-12-08T20:44:47.102962+00:00
- file_path: .gitoza/test/cases/handbook.gitoza.test/checkout/hb-checkout-smoke.md
  case_id: hb-checkout-smoke
  title: Checkout smoke test
  priority: medium
  tags:
  - handbook
  - checkout
  requirement_ids:
  - GITO-LINK01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/getting-started/hb-dashboard-metrics-001.md
  case_id: hb-dashboard-metrics-001
  title: Dashboard case counts match Test Repository
  priority: low
  tags:
  - handbook
  - dashboard
  requirement_ids:
  - GITO-DASH01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/getting-started/hb-open-library-001.md
  case_id: hb-open-library-001
  title: Open Library welcome page
  priority: medium
  tags:
  - handbook
  - getting-started
  - wiki
  requirement_ids:
  - GITO-WIKI01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/getting-started/hb-sync-draft-001.md
  case_id: hb-sync-draft-001
  title: Sync drafting awareness
  priority: low
  tags:
  - handbook
  - sync
  requirement_ids:
  - GITO-SYNC01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/getting-started/hb-welcome-001.md
  case_id: hb-welcome-001
  title: Explore the handbook in Gitoza
  priority: medium
  tags:
  - handbook
  - getting-started
  requirement_ids:
  - GITO-PZWZHT
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/linking/hb-export-story-001.md
  case_id: hb-export-story-001
  title: Export story smoke path
  priority: medium
  tags:
  - handbook
  - export
  requirement_ids:
  - GITO-STOR01
  - GITO-HIGH01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/linking/hb-filter-tickets-001.md
  case_id: hb-filter-tickets-001
  title: Filter tickets by tag and status
  priority: medium
  tags:
  - handbook
  - filters
  - search
  requirement_ids:
  - GITO-SRCH01
  - GITO-TAGS01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/linking/hb-release-ticket-001.md
  case_id: hb-release-ticket-001
  title: Release field on handbook tickets
  priority: low
  tags:
  - handbook
  - releases
  requirement_ids:
  - GITO-REL01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/linking/hb-wiki-link-001.md
  case_id: hb-wiki-link-001
  title: Navigate wiki link from a ticket
  priority: medium
  tags:
  - handbook
  - wiki
  - linking
  requirement_ids:
  - GITO-WIKI01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-button-changes-001.md
  case_id: hb-sync-button-changes-001
  title: Sync button visible when workspace has changes
  priority: high
  tags:
  - handbook
  - sync
  - git
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-confirm-changes-001.md
  case_id: hb-sync-confirm-changes-001
  title: Confirm Changes starts the sync pipeline
  priority: high
  tags:
  - handbook
  - sync
  - git
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-conflict-keep-mine-001.md
  case_id: hb-sync-conflict-keep-mine-001
  title: Resolve conflict with Keep mine
  priority: high
  tags:
  - handbook
  - sync
  - git
  - conflict
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-conflict-keep-shared-001.md
  case_id: hb-sync-conflict-keep-shared-001
  title: Resolve conflict with Keep shared
  priority: high
  tags:
  - handbook
  - sync
  - git
  - conflict
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-detail-diff-001.md
  case_id: hb-sync-detail-diff-001
  title: Selecting a change shows detail diff
  priority: high
  tags:
  - handbook
  - sync
  - git
  - diff
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-fetch-rebase-001.md
  case_id: hb-sync-fetch-rebase-001
  title: Sync pipeline performs fetch then rebase
  priority: high
  tags:
  - handbook
  - sync
  - git
  - rebase
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-group-cases-001.md
  case_id: hb-sync-group-cases-001
  title: Cases group lists changed test cases
  priority: medium
  tags:
  - handbook
  - sync
  - git
  - cases
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-group-config-001.md
  case_id: hb-sync-group-config-001
  title: Config group lists workspace config changes
  priority: medium
  tags:
  - handbook
  - sync
  - git
  - config
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-group-run-001.md
  case_id: hb-sync-group-run-001
  title: Run group lists changed test run results
  priority: medium
  tags:
  - handbook
  - sync
  - git
  - test-run
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-group-ticket-001.md
  case_id: hb-sync-group-ticket-001
  title: Ticket group lists changed tickets
  priority: medium
  tags:
  - handbook
  - sync
  - git
  - tickets
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-group-wiki-001.md
  case_id: hb-sync-group-wiki-001
  title: Wiki group lists changed Library pages
  priority: medium
  tags:
  - handbook
  - sync
  - git
  - wiki
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/sync/hb-sync-push-001.md
  case_id: hb-sync-push-001
  title: Successful sync pushes and clears local diffs
  priority: high
  tags:
  - handbook
  - sync
  - git
  - push
  requirement_ids:
  - GITO-SYNC02
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-repository/hb-repo-filter-tag-001.md
  case_id: hb-repo-filter-tag-001
  title: Filter cases by tag in Test Repository
  priority: medium
  tags:
  - handbook
  - test-repository
  - search
  requirement_ids:
  - GITO-SRCH01
  - GITO-TAGS01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-repository/hb-repo-requirement-link-001.md
  case_id: hb-repo-requirement-link-001
  title: Navigate from case to linked ticket
  priority: low
  tags:
  - handbook
  - test-repository
  - linking
  requirement_ids:
  - GITO-LINK01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-run/hb-run-add-cases-001.md
  case_id: hb-run-add-cases-001
  title: Add cases with folder bulk-select and preview
  priority: high
  tags:
  - handbook
  - test-run
  requirement_ids:
  - GITO-LINK01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-run/hb-run-create-001.md
  case_id: hb-run-create-001
  title: Create a test run inline
  priority: medium
  tags:
  - handbook
  - test-run
  requirement_ids:
  - GITO-LINK01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-run/hb-run-pass-fail-001.md
  case_id: hb-run-pass-fail-001
  title: Record Pass and Fail with folder badge rollup
  priority: high
  tags:
  - handbook
  - test-run
  requirement_ids:
  - GITO-LINK01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-run/hb-run-search-add-001.md
  case_id: hb-run-search-add-001
  title: Add cases using Filter cases search
  priority: medium
  tags:
  - handbook
  - test-run
  - search
  requirement_ids:
  - GITO-SRCH01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/test-run/hb-run-sync-001.md
  case_id: hb-run-sync-001
  title: Sync run results to remote
  priority: medium
  tags:
  - handbook
  - test-run
  - sync
  requirement_ids:
  - GITO-SYNC01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
- file_path: .gitoza/test/cases/handbook.gitoza.test/wiki/hb-editor-mermaid-001.md
  case_id: hb-editor-mermaid-001
  title: Mermaid and table render in Library
  priority: medium
  tags:
  - handbook
  - editor
  - wiki
  requirement_ids:
  - GITO-EDIT01
  picked_at_sha: 0fb05d3d982e4436b260ff5f6627fa8368ef19fb
run_id: R-5AMCS4
---

