---
status: draft
system: tasks
created: 2026-12-25
owners:
  - kandev
---

# Workflow PR events at first step entry

## Overview

A request merged moments before its task reaches a review step never fires,
because the merge is older than the entry. A common case: the merge lands while
the agent finishes its turn and the turn then advances the task.

This is a proposal. It changes GitHub behavior as well as GitLab, so it needs
maintainer agreement before any implementation plan is written. If accepted it
amends AC-TASKS-WORKFLOW-PR-EVENTS-001.5 and the out-of-scope line about step
entry in [Workflow PR lifecycle events](workflow-pr-lifecycle-events.md).

## Requirements

### REQ-TASKS-WORKFLOW-PR-ENTRY-001: Already merged at first automatic entry

- **AC-TASKS-WORKFLOW-PR-ENTRY-001.1:** When a task enters a step that declares
  `on_pr_merged` for the first time, the entry was not made by a person, and
  every linked request is already merged, the actions shall run once.
- **AC-TASKS-WORKFLOW-PR-ENTRY-001.2:** An entry made by a person, and any later
  entry into a step the task has been in before, shall leave the task on the
  step.
- **AC-TASKS-WORKFLOW-PR-ENTRY-001.3:** An entry caused by `on_pr_merged` or
  `on_pr_closed` shall not run the check, so one merge moves a task once.
- **AC-TASKS-WORKFLOW-PR-ENTRY-001.4:** GitHub and GitLab requests shall behave
  the same.
- **AC-TASKS-WORKFLOW-PR-ENTRY-001.5:** For a step with a work-in-progress
  limit, the check shall run when the task is admitted, not while it is queued.

## Out of scope

- Closed, unmerged requests.
- Re-evaluating tasks that are already on a step when the feature ships.

## Open questions

1. A task whose only linked request is an earlier, already merged one (a design
   change, with the code request not yet opened) would advance on first entry.
   Should the merge have to be recent, for example at or after the entry into
   the step the task just left?
2. Should an agent's own `move_task_kandev` count as automatic? The proposal
   says yes: it is not a person.
