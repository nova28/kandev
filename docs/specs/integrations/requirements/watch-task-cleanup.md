---
status: draft
system: integrations
created: 2026-09-22
owners:
  - kandev
---

# Watch task cleanup

## Overview

Integration cleanup must preserve provider capacity for active work. Historical
tasks must not generate repeated provider requests. Integrations own this
contract because they select cleanup candidates and request provider state.

## Requirements

### REQ-INTEGRATIONS-WATCH-CLEANUP-001: Cleanup eligibility

- **AC-INTEGRATIONS-WATCH-CLEANUP-001.1:** Every archived or deleted task shall generate zero provider state requests during a cleanup sweep. This applies to GitHub reviews and issues, GitLab reviews and issues, and Azure DevOps reviews and work items.
- **AC-INTEGRATIONS-WATCH-CLEANUP-001.2:** In a collection containing active, archived, deleted, and unassigned records, each existing unarchived task shall remain eligible independently. Eligibility shall not depend on another record's state.
- **AC-INTEGRATIONS-WATCH-CLEANUP-001.3:** GitHub reservations without an assigned task shall remain eligible. Terminal reservations shall be removed under `auto` and `always`, without increasing the deleted-task count. `never` shall preserve them without provider requests.
- **AC-INTEGRATIONS-WATCH-CLEANUP-001.4:** Existing policies shall remain effective for active tasks. `never` shall make no cleanup state requests. `always` shall delete terminal tasks. `auto` shall preserve user-engaged tasks and existing lifecycle-prompt protections.
- **AC-INTEGRATIONS-WATCH-CLEANUP-001.5:** Background and manual cleanup shall use the same task eligibility rules. Watch reset, explicit watch deletion, workspace authorization, and deduplication shall retain their existing behavior.

- **AC-INTEGRATIONS-WATCH-CLEANUP-001.6:** Review cleanup shall request only PR state and, for open PRs, review and viewer identity evidence. It shall not request comments, checks, workflow runs, or workflow jobs.

### REQ-INTEGRATIONS-WATCH-CLEANUP-002: GitHub rate-limit termination

- **AC-INTEGRATIONS-WATCH-CLEANUP-002.1:** After a GitHub cleanup batch receives a recognized rate-limit error, it shall start no further row checks. Completed deletions shall remain counted. Unprocessed tasks and reservations shall remain intact.
- **AC-INTEGRATIONS-WATCH-CLEANUP-002.2:** Rate-limit recognition shall include HTTP 429 and HTTP 403 responses indicating rate limits or abuse detection. An unrelated HTTP 403 shall not be classified as a rate limit.
- **AC-INTEGRATIONS-WATCH-CLEANUP-002.3:** A cleanup sweep shall return its rate-limit error to its caller. That poll cycle shall skip its remaining cleanup calls after this error. Ordinary row errors shall preserve the row and retain existing continuation behavior.
- **AC-INTEGRATIONS-WATCH-CLEANUP-002.4:** A later scheduled sweep shall remain able to retry. Cancellation shall stop remaining batch work. Requests already running within one feedback fetch may finish or be cancelled.

### REQ-INTEGRATIONS-WATCH-CLEANUP-003: Hold review tasks for a due workflow rule

A **due rule** is a `on_pr_merged` or `on_pr_closed` action on the task's
current step that matches the outcome cleanup observed, has not run for it, and
can still run under
[Workflow PR lifecycle events](../../tasks/requirements/workflow-pr-lifecycle-events.md).

- **AC-INTEGRATIONS-WATCH-CLEANUP-003.1:** Under `auto`, background and manual cleanup shall retain a GitHub or GitLab review task while it has a due rule, including when Kandev has not yet stored the merged or closed state.
- **AC-INTEGRATIONS-WATCH-CLEANUP-003.2:** The hold shall end 15 minutes after cleanup first held the task, measured by Kandev and preserved across restarts, not by the provider's merge or close time.
- **AC-INTEGRATIONS-WATCH-CLEANUP-003.3:** When the rule has run or can no longer run, the next sweep shall apply the normal `auto` conditions.
- **AC-INTEGRATIONS-WATCH-CLEANUP-003.4:** When Kandev cannot determine whether a rule is due, it shall retain the task for that sweep.
- **AC-INTEGRATIONS-WATCH-CLEANUP-003.5:** `never` and `always` shall keep their current behavior.

## Exclusions

No cleanup policy, task retention setting, UI control, or provider credential
contract is added. The hold limit is not configurable. Unarchived tasks on a Done step remain active candidates.
This contract does not guarantee spare quota against unrelated API consumers.
GitLab and Azure DevOps reservation semantics remain unchanged.

## Implementation plans

- [Watch cleanup rule hold](../../../plans/watch-cleanup-rule-hold/plan.md)
