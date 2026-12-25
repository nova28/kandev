---
id: "01-unwatched-refresh"
specification_version: 1
title: "Refresh unwatched linked MRs"
status: pending
wave: 1
depends_on: []
finishes_after: []
plan: "plan.md"
requirements:
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-001
acceptance_criteria:
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.1
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.3
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.4
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.5
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.6
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.7
system_design:
  - ../../specs/integrations/system-design/gitlab-mr-refresh.md
---

# Task 01: Refresh unwatched linked MRs

## Summary

The monitor refreshes open linked MRs that no live watch or automation switch covers, within a fixed budget per pass.

## In scope

- Candidate query, grouping, rotating cursor, four workers and per-read timeout.
- State-only write and full sync on a state change.
- Archive filter on the automation lifecycle selection.

## Out of scope

- Watch selection and project discovery (task 02).
- Approval and pipeline freshness for unwatched MRs.

## Acceptance

- An unwatched merged or closed MR is stored and published without a session.
- A failing or rate-limited read affects only what AC 001.3 and 001.4 allow.
- More than 50 candidates are all read before a repeat, one request each while unchanged.

## Scenarios

```json
{"version":1,"inputs":["apps/backend/internal/gitlab/poller.go","apps/backend/internal/gitlab/store.go","apps/backend/internal/gitlab/store_task_mr_link.go","apps/backend/internal/gitlab/service.go","apps/backend/internal/gitlab/store_mr_automation.go","apps/backend/internal/gitlab/service_mr_refresh.go","apps/backend/internal/gitlab/service_mr_refresh_test.go"],"scenarios":[{"id":"unwatched-merge","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.1","AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.5"],"setup":"a linked open MR with no watch, plus one on a foreign host","action":"run one pass","expected":"the matching row is merged and published once, the foreign one is not read","check":"TestRefreshUnwatchedMRs_PublishesMergeWithoutSession in gitlab","owner":"01-unwatched-refresh","surfaces":[]},{"id":"isolation","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.3","AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.4"],"setup":"two MRs on one task, one returning 503, and a 429 case","action":"run one pass","expected":"the healthy close is published, and no further read starts for a rate-limited workspace","check":"TestRefreshUnwatchedMRs_IsolatesFailures in gitlab","owner":"01-unwatched-refresh","surfaces":[]},{"id":"budget","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.6","AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.7"],"setup":"120 candidates, shared links, merged and archived rows","action":"run three passes","expected":"at most 50 reads per pass, one per MR, all 120 covered, none for merged or archived","check":"TestRefreshUnwatchedMRs_BoundsReads in gitlab","owner":"01-unwatched-refresh","surfaces":[]}]}
```

## Verification

- `unwatched-merge` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.1, AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.5): a linked open MR with no watch, plus one on a foreign host; run one pass; expect the matching row is merged and published once, the foreign one is not read. Check: TestRefreshUnwatchedMRs_PublishesMergeWithoutSession in gitlab.
- `isolation` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.3, AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.4): two MRs on one task, one returning 503, and a 429 case; run one pass; expect the healthy close is published, and no further read starts for a rate-limited workspace. Check: TestRefreshUnwatchedMRs_IsolatesFailures in gitlab.
- `budget` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.6, AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.7): 120 candidates, shared links, merged and archived rows; run three passes; expect at most 50 reads per pass, one per MR, all 120 covered, none for merged or archived. Check: TestRefreshUnwatchedMRs_BoundsReads in gitlab.

```bash
(cd apps/backend && go test -race ./internal/gitlab/ -run 'RefreshUnwatchedMRs|Poller')
```

## Files likely touched

- `apps/backend/internal/gitlab/service_mr_refresh.go`
- `apps/backend/internal/gitlab/service_mr_refresh_test.go`
- `apps/backend/internal/gitlab/poller.go`
- `apps/backend/internal/gitlab/store_task_mr_link.go`
- `apps/backend/internal/gitlab/store_mr_automation.go`

## Dependencies

None

## Risks

- The state-only write must not blank approval or pipeline columns.
- Store tests must also pass on PostgreSQL dialect rebinding.

## Parallelism

`sequential`

## Inputs

- Design: Unwatched MR refresh; Budget and failure isolation.
- `syncTaskMRStrictWithObservation` and `refreshTaskMRFromWatch`.

## Results

Pending.
