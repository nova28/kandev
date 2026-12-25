---
created: 2026-12-25
status: draft
requirements:
  - REQ-INTEGRATIONS-WATCH-CLEANUP-003
system_design:
  - ../../specs/integrations/system-design/watch-task-cleanup.md
legacy_specs: []
---

# Implementation Plan: Watch cleanup rule hold

## Overview

Stop Auto cleanup deleting a review task before its merge or close rule runs. One PR, after the GitLab refresh PR.

## Scope

### In scope

- AC-INTEGRATIONS-WATCH-CLEANUP-003.

### Out of scope

- Refresh behavior and first-entry evaluation.
- Publication is deferred to the assigned PR step.

## Technical approach

The orchestrator answers one question and the two cleanup paths consult it, with one nullable timestamp column per review table.

## Tests

The work order names the predicate test and one test per provider.

## Work orders

- [ ] [Task 01: Hold review tasks while a rule is due](task-01-rule-hold.md)

## Verification results

Pending.

## Risks

- A task whose merge set waits on another open request is held only 15 minutes.

## Open questions

- Is 15 minutes the right limit?
