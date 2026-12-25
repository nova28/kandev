---
id: "03-two-workflow-regression"
specification_version: 1
title: "Prove author and reviewer tasks both move"
status: pending
wave: 3
depends_on:
  - 01-unwatched-refresh
  - 02-finished-watches
finishes_after: []
plan: "plan.md"
requirements:
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-001
acceptance_criteria:
  - AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.2
system_design:
  - ../../specs/integrations/system-design/gitlab-mr-refresh.md
---

# Task 03: Prove author and reviewer tasks both move

## Summary

An integrated test runs the monitor against real stores and the orchestrator with two workflows, and the public docs drop the unpolled-MR limit.

## In scope

- Merge and close journeys for author and review tasks.
- `docs/public/workflow-tips.md` limit and spec status updates.

## Out of scope

- Browser tests: no rendered change.
- A live GitLab instance.

## Acceptance

- One merge moves each task once by its own rule, with no agent turn.
- The close journey runs only `on_pr_closed`.

## Scenarios

```json
{"version":1,"inputs":["apps/backend/internal/backendapp/gitlab_mr_refresh_workflow_test.go","apps/backend/internal/gitlab/poller.go","apps/backend/internal/gitlab/service_mr_refresh.go","apps/backend/internal/gitlab/service_mr_discovery.go","apps/backend/internal/orchestrator/event_handlers_gitlab.go","docs/public/workflow-tips.md"],"scenarios":[{"id":"two-workflows","ac":["AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.2"],"setup":"author and review tasks in two workflows link one MR, only the author has a watch, automation off, cleanup never","action":"merge (then, separately, close) in the mock and run one pass","expected":"one transition per task and no agent turn","check":"TestGitLabMRRefresh_AuthorAndReviewerWorkflows in backendapp","owner":"03-two-workflow-regression","surfaces":[]}]}
```

## Verification

- `two-workflows` (AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.2): author and review tasks in two workflows link one MR, only the author has a watch, automation off, cleanup never; merge (then, separately, close) in the mock and run one pass; expect one transition per task and no agent turn. Check: TestGitLabMRRefresh_AuthorAndReviewerWorkflows in backendapp.

```bash
(cd apps/backend && go test -race ./internal/backendapp/ -run GitLabMRRefresh)
python3 scripts/list-docs.py validate
python3 scripts/lint-spec-files.py --all
```

## Files likely touched

- `apps/backend/internal/backendapp/gitlab_mr_refresh_workflow_test.go`
- `docs/public/workflow-tips.md`

## Dependencies

01-unwatched-refresh, 02-finished-watches

## Risks

- The poller pass must be callable from outside the package; add a narrow exported method if needed.

## Parallelism

`sequential`

## Inputs

- oldwin's scenario in issue #6167.

## Results

Pending.
