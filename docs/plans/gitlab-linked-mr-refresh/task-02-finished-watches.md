---
id: "02-finished-watches"
specification_version: 1
title: "Stop polling finished watches and discover new MRs"
status: pending
wave: 2
depends_on:
  - 01-unwatched-refresh
finishes_after: []
plan: "plan.md"
requirements:
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-002
acceptance_criteria:
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.1
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.2
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.3
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.4
system_design:
  - ../../specs/integrations/system-design/gitlab-mr-refresh.md
---

# Task 02: Stop polling finished watches and discover new MRs

## Summary

Dormant and archived watches are no longer read one by one. One open-MR listing per workspace and project finds reopened and new MRs.

## In scope

- Watch classification query.
- `ListOpenProjectMRs` on PAT, `glab`, mock and no-op clients.
- Matching, repointing and truncation fallback.

## Out of scope

- Deleting watch rows.
- Member-task binding (card c02b8d55).

## Acceptance

- Merged, closed and archived watches cause no per-watch read and stay listed in the UI.
- A reopened or new MR is picked up in one pass.
- Searching watches cost one listing per project, plus paging.

## Scenarios

```json
{"version":1,"inputs":["apps/backend/internal/gitlab/client.go","apps/backend/internal/gitlab/pat_client.go","apps/backend/internal/gitlab/glab_client.go","apps/backend/internal/gitlab/mock_client.go","apps/backend/internal/gitlab/noop_client.go","apps/backend/internal/gitlab/store_watches.go","apps/backend/internal/gitlab/poller.go","apps/backend/internal/gitlab/service_watches.go","apps/backend/internal/gitlab/service_mr_discovery.go","apps/backend/internal/gitlab/service_mr_discovery_test.go"],"scenarios":[{"id":"dormant","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.1","AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.4"],"setup":"watches on merged, closed, locked, archived and open MRs","action":"run one pass","expected":"only locked and open are read, and the UI list shows all","check":"TestRunMRMonitor_SkipsFinishedWatches in gitlab","owner":"02-finished-watches","surfaces":[]},{"id":"rediscovery","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.2"],"setup":"a dormant watch whose MR is reopened or replaced, and a closed link without a watch","action":"run one pass","expected":"the watch and row follow the open MR","check":"TestRunMRMonitor_RediscoversOpenMRs in gitlab","owner":"02-finished-watches","surfaces":[]},{"id":"listing-cost","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.3"],"setup":"20 searching watches in two projects and a truncated listing","action":"run one pass","expected":"one listing per project and bounded branch fallback","check":"TestRunMRMonitor_ListsPerProject in gitlab","owner":"02-finished-watches","surfaces":[]}]}
```

## Verification

- `dormant` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.1, AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.4): watches on merged, closed, locked, archived and open MRs; run one pass; expect only locked and open are read, and the UI list shows all. Check: TestRunMRMonitor_SkipsFinishedWatches in gitlab.
- `rediscovery` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.2): a dormant watch whose MR is reopened or replaced, and a closed link without a watch; run one pass; expect the watch and row follow the open MR. Check: TestRunMRMonitor_RediscoversOpenMRs in gitlab.
- `listing-cost` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.3): 20 searching watches in two projects and a truncated listing; run one pass; expect one listing per project and bounded branch fallback. Check: TestRunMRMonitor_ListsPerProject in gitlab.

```bash
(cd apps/backend && go test -race ./internal/gitlab/)
```

## Files likely touched

- `apps/backend/internal/gitlab/client.go`
- `apps/backend/internal/gitlab/pat_client.go`
- `apps/backend/internal/gitlab/glab_client.go`
- `apps/backend/internal/gitlab/mock_client.go`
- `apps/backend/internal/gitlab/noop_client.go`
- `apps/backend/internal/gitlab/store_watches.go`
- `apps/backend/internal/gitlab/service_mr_discovery.go`

## Dependencies

01-unwatched-refresh

## Risks

- Card c02b8d55 edits the same watch refresh; rebase whichever lands second.
- A fork MR can share a source branch name, as with `FindMRByBranch` today.

## Parallelism

`sequential`

## Inputs

- Design: Watch selection; Project discovery.
- Card 698fcbdb (production measurements).

## Results

Pending.
