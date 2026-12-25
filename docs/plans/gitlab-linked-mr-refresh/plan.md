---
created: 2026-12-25
status: draft
requirements:
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-001
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-002
system_design:
  - ../../specs/integrations/system-design/gitlab-mr-refresh.md
legacy_specs: []
---

# Implementation Plan: GitLab linked MR refresh

## Overview

Refresh linked GitLab MRs without a session and stop polling finished watches, in one PR. Unwatched refresh comes first because it adds reads; finished-watch selection then removes far more; the integrated test closes.

## Scope

### In scope

- AC-INTEGRATIONS-GITLAB-MR-REFRESH-001 and 002.

### Out of scope

- GitHub, first-entry evaluation, cleanup hold.
- Publication is deferred to the assigned PR step.

## Technical approach

All changes stay in `internal/gitlab`: a new pass structure in `Poller.runMRMonitor`, two store selections, one client method and no schema change. The orchestrator is unchanged.

## Tests

Each work order names its tests. Task 03 owns the integrated two-workflow journey.

## Work orders

- [ ] [Task 01: Refresh unwatched linked MRs](task-01-unwatched-refresh.md)
- [ ] [Task 02: Stop polling finished watches](task-02-finished-watches.md)
- [ ] [Task 03: Two-workflow regression](task-03-two-workflow-regression.md)

## Verification results

Pending.

## Risks

- A first pass after upgrade can move tasks whose MR merged while they sat on a rule step. That is intended.
- Unwatched MRs are revisited every ceil(n/50) minutes.

## Open questions

- The limits (50 reads, 4 workers, 10 s, 5 pages) are constants.
- oldwin offered to contribute the two-workflow case. Who writes task 03?
