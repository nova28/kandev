---
status: draft
system: integrations
requirements:
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-001
  - REQ-INTEGRATIONS-GITLAB-MR-REFRESH-002
created: 2026-12-25
owners:
  - kandev
---

# GitLab merge request refresh design

## Purpose and boundaries

The GitLab integration owns which merge requests `Poller.runMRMonitor` reads.
It keeps publishing `gitlab.task_mr.updated`; the orchestrator's evaluation in
[Workflow PR lifecycle events](../../tasks/system-design/workflow-pr-lifecycle-events.md)
is unchanged. No link path changes, so existing rows are covered too.

## Requirement mapping

| Acceptance criteria | Design sections |
| --- | --- |
| `AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.1`, `.2`, `.5` | Unwatched MR refresh |
| `AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.3`, `.4`, `.6` | Budget and failure isolation |
| `AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.7`, `002.1`, `002.4` | Watch selection |
| `AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.2`, `.3` | Project discovery |

## Pass structure

Each pass runs four selections in order. All of them skip archived tasks.

1. Live watches, through the existing `CheckMRWatch`.
2. Project discovery for dormant and searching watches.
3. Automation lifecycle sync (`ListAutomationSubscribedTaskMRs`), unchanged
   apart from the archive filter.
4. Unwatched MR refresh.

## Watch selection

A new store query replaces `ListActiveMRWatches` as the poller's input. It joins
`tasks` (`archived_at IS NULL`) and classifies each watch:

- **live:** `mr_iid > 0` and the `gitlab_task_mrs` row with the same task,
  repository, project and IID is absent, or neither `merged` nor `closed`
  (`locked` stays live);
- **dormant:** that row is `merged` or `closed`;
- **searching:** `mr_iid = 0`.

Nothing is deleted. `ListActiveMRWatchesForWorkspace`, used by the UI, is not
changed.

## Project discovery

Dormant watches, searching watches and `closed` linked rows are grouped by
workspace and project path. For each group a new `Client` method,
`ListOpenProjectMRs`, lists open MRs newest first, 100 per page, at most five
pages. PAT, `glab`, mock and no-op clients implement it.

- A searching or dormant watch matches by source branch, as `FindMRByBranch`
  does. The watch is pointed at the IID and refreshed through `CheckMRWatch`.
- A closed linked row matches by IID and gets a full sync.
- When the listing is truncated, unmatched searching watches use
  `FindMRByBranch` from a rotating set of at most 50 per pass.

This replaces one branch lookup per searching watch per pass.

## Unwatched MR refresh

The candidates are `gitlab_task_mrs` rows that are neither `merged` nor
`closed`, on unarchived tasks, minus rows covered by a live watch or an
automation switch. Rows are grouped by workspace, host, project path and IID.
The workspace client's origin must match the row host, as in
`syncTaskMRStrictWithObservation`; otherwise the group is skipped.

One `GetMR` reads each group. When the state still matches, only
`last_synced_at`, title, draft and head SHA are written. When it changed, one
`GetMRStatus` runs and each row in the group goes through the existing upsert,
comparison-target reconciliation and `publishTaskMRUpdated`. Approval and
pipeline columns are never overwritten with empty values.

No session is read or created. The orchestrator already applies its own rules
for tasks with waiting, completed or absent sessions.

## Budget and failure isolation

A pass takes at most 50 groups, ordered by group key, starting after the last
key of the previous pass and wrapping. The cursor is in memory, so a restart
starts from the beginning. Four workers run the groups, each with a 10 second
timeout. A failure is logged and leaves that group's rows untouched; the cursor
still advances. A rate-limit response drops the remaining groups of that
workspace for the pass. Publication happens per row as each group finishes.

## Compatibility and limits

No schema change. Stale rows that are already merged on GitLab are updated on
their first read; the step-arrival rule stops an outcome older than the current
step from moving a task. An event lost between the row write and the evaluation
is not re-read, which matches the watch path today.
