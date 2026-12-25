---
status: draft
system: tasks
requirements:
  - REQ-TASKS-WORKFLOW-PR-ENTRY-001
created: 2026-12-25
owners:
  - kandev
---

# Workflow PR events at first step entry design

## Purpose and boundaries

A proposal that adds one entry point to the evaluation in
[Workflow PR lifecycle events](workflow-pr-lifecycle-events.md). It reads stored
linked rows only and makes no provider request.

## Requirement mapping

| Acceptance criteria | Design sections |
| --- | --- |
| `AC-TASKS-WORKFLOW-PR-ENTRY-001.1`, `.4` | Evaluation |
| `AC-TASKS-WORKFLOW-PR-ENTRY-001.2` | Entry classification |
| `AC-TASKS-WORKFLOW-PR-ENTRY-001.3`, `.5` | Hook points |

## Entry classification

`task_step_transitions` already records `trigger` and `actor_kind` per entry.
An entry qualifies when its `actor_kind` is not human and no earlier row of the
task has the same `to_workflow_step_id`. `StepTransition` does not expose
`actor_kind` today, so the read gains that field and an existence query.

The ledger trigger cannot identify a PR rule move: it records `engine_transition`
for turn completion and PR events alike. Exclusion of PR rule moves is
therefore done at the hook, not by reading the ledger.

## Hook points

The check runs after the entry's own `on_enter` lifecycle has been dispatched,
from the two places that complete an entry: the engine transition path
(`applyEngineTransitionWithCommitResultMode`) for triggers other than
`on_pr_merged` and `on_pr_closed`, and `handleTaskMoved` for service, MCP and
queue promotion moves. A queued, unadmitted entry is skipped.

Open for implementation: whether an `auto_start_agent` on the entered step
should be suppressed when the check is about to move the task on. Agent
auto-start is already skipped for tasks whose PRs are terminal.

## Evaluation

The check builds the linked set with `allTaskChanges`, requires all of it to be
merged, and runs `processTaskPRWorkflowEvent` with the arrival comparison
disabled for this qualifying entry. The commit fence on the current step and
arrival identity, the operation ledger and bounded retry are unchanged.

## Alternatives

A time window around the entry avoids the ledger read but cannot separate a
first arrival from a return, and depends on provider and local clocks agreeing.
