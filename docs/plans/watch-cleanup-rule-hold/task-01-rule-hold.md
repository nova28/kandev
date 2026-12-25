---
id: "01-rule-hold"
specification_version: 1
title: "Hold review tasks while a workflow rule is due"
status: pending
wave: 1
depends_on: []
finishes_after: []
plan: "plan.md"
requirements:
  - REQ-INTEGRATIONS-WATCH-CLEANUP-003
acceptance_criteria:
  - AC-INTEGRATIONS-WATCH-CLEANUP-003.1
  - AC-INTEGRATIONS-WATCH-CLEANUP-003.2
  - AC-INTEGRATIONS-WATCH-CLEANUP-003.3
  - AC-INTEGRATIONS-WATCH-CLEANUP-003.4
  - AC-INTEGRATIONS-WATCH-CLEANUP-003.5
system_design:
  - ../../specs/integrations/system-design/watch-task-cleanup.md
---

# Task 01: Hold review tasks while a workflow rule is due

## Summary

Auto cleanup keeps a GitHub or GitLab review task while its merge or close rule is due, for at most 15 minutes.

## In scope

- `PRWorkflowRuleDue` in the orchestrator and its wiring.
- `rule_hold_started_at` columns and both cleanup paths.

## Out of scope

- New settings, and issue-watch or Azure DevOps cleanup.
- Changes to `never` or `always`.

## Acceptance

- A due rule retains the task until it runs or 15 minutes pass from the first hold.
- An unknown answer retains; `never` and `always` are unchanged.

## Scenarios

```json
{"version":1,"inputs":["apps/backend/internal/orchestrator/event_handlers_github_pr_workflow.go","apps/backend/internal/orchestrator/event_handlers_pr_workflow_change.go","apps/backend/internal/github/service_cleanup.go","apps/backend/internal/github/store.go","apps/backend/internal/gitlab/service_cleanup.go","apps/backend/internal/gitlab/store.go","apps/backend/internal/backendapp/services.go","apps/backend/internal/orchestrator/pr_workflow_rule_due_test.go","apps/backend/internal/github/service_cleanup_rule_hold_test.go","apps/backend/internal/gitlab/service_cleanup_rule_hold_test.go"],"scenarios":[{"id":"due-predicate","ac":["AC-INTEGRATIONS-WATCH-CLEANUP-003.1","AC-INTEGRATIONS-WATCH-CLEANUP-003.3"],"setup":"a task on a rule step with a stored open request, then after the rule ran, then on a later step","action":"ask the predicate","expected":"due, not due, not due","check":"TestPRWorkflowRuleDue in orchestrator","owner":"01-rule-hold","surfaces":[]},{"id":"github-hold","ac":["AC-INTEGRATIONS-WATCH-CLEANUP-003.1","AC-INTEGRATIONS-WATCH-CLEANUP-003.2","AC-INTEGRATIONS-WATCH-CLEANUP-003.4","AC-INTEGRATIONS-WATCH-CLEANUP-003.5"],"setup":"a merged GitHub review PR, a due rule, an old merge time and a controllable clock","action":"run scheduled and manual sweeps across a restart","expected":"retained until 15 minutes from the first hold, retained on error, never and always unchanged","check":"TestReviewCleanup_HoldsForDueRule in github","owner":"01-rule-hold","surfaces":[]},{"id":"gitlab-hold","ac":["AC-INTEGRATIONS-WATCH-CLEANUP-003.1","AC-INTEGRATIONS-WATCH-CLEANUP-003.2","AC-INTEGRATIONS-WATCH-CLEANUP-003.4","AC-INTEGRATIONS-WATCH-CLEANUP-003.5"],"setup":"the same for a GitLab review MR","action":"run the manual sweep","expected":"the same outcomes","check":"TestReviewCleanup_HoldsForDueRule in gitlab","owner":"01-rule-hold","surfaces":[]}]}
```

## Verification

- `due-predicate` (AC-INTEGRATIONS-WATCH-CLEANUP-003.1, AC-INTEGRATIONS-WATCH-CLEANUP-003.3): a task on a rule step with a stored open request, then after the rule ran, then on a later step; ask the predicate; expect due, not due, not due. Check: TestPRWorkflowRuleDue in orchestrator.
- `github-hold` (AC-INTEGRATIONS-WATCH-CLEANUP-003.1, AC-INTEGRATIONS-WATCH-CLEANUP-003.2, AC-INTEGRATIONS-WATCH-CLEANUP-003.4, AC-INTEGRATIONS-WATCH-CLEANUP-003.5): a merged GitHub review PR, a due rule, an old merge time and a controllable clock; run scheduled and manual sweeps across a restart; expect retained until 15 minutes from the first hold, retained on error, never and always unchanged. Check: TestReviewCleanup_HoldsForDueRule in github.
- `gitlab-hold` (AC-INTEGRATIONS-WATCH-CLEANUP-003.1, AC-INTEGRATIONS-WATCH-CLEANUP-003.2, AC-INTEGRATIONS-WATCH-CLEANUP-003.4, AC-INTEGRATIONS-WATCH-CLEANUP-003.5): the same for a GitLab review MR; run the manual sweep; expect the same outcomes. Check: TestReviewCleanup_HoldsForDueRule in gitlab.

```bash
(cd apps/backend && go test -race ./internal/orchestrator/ -run PRWorkflowRuleDue)
(cd apps/backend && go test -race ./internal/github/ ./internal/gitlab/ -run 'Cleanup')
```

## Files likely touched

- `apps/backend/internal/orchestrator/event_handlers_github_pr_workflow.go`
- `apps/backend/internal/github/service_cleanup.go`
- `apps/backend/internal/github/store.go`
- `apps/backend/internal/gitlab/service_cleanup.go`
- `apps/backend/internal/gitlab/store.go`
- `apps/backend/internal/backendapp/services.go`

## Dependencies

None. Merge after the GitLab refresh PR, which makes a GitLab rule able to run for review tasks.

## Risks

- An additive column migration must be safe on existing SQLite and PostgreSQL databases.
- GitHub retention changes; tell the maintainer in the PR.

## Parallelism

`sequential`

## Inputs

- Design: Due workflow rule hold.

## Results

Pending.
