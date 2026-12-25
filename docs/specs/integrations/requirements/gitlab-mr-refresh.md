---
status: draft
system: integrations
created: 2026-12-25
owners:
  - kandev
---

# GitLab merge request refresh

## Overview

Kandev must learn that a linked merge request was merged or closed, whichever
way the request was linked, without spending GitLab requests on work that is
finished. Workflow reactions to that state are owned by
[Workflow PR lifecycle events](../../tasks/requirements/workflow-pr-lifecycle-events.md).

## Terminology

- **Linked MR:** A merge request associated with a task.
- **Refresh watch:** A session and branch record that the merge request monitor
  polls.
- **Unwatched MR:** An open linked MR that no live refresh watch and no
  automation switch covers. Review Watch, workspace URL and MCP links create
  these.
- **Pass:** One run of the merge request monitor, once a minute.

## Requirements

### REQ-INTEGRATIONS-GITLAB-MR-REFRESH-001: Refresh without a session

- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.1:** The stored state of an unwatched
  MR on an unarchived task shall be refreshed with no session, refresh watch or
  automation switch, including when it was linked by a Review Watch, a
  workspace URL or MCP.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.2:** When an author task and a review
  task in two workflows link the same MR, and only the author task has a refresh
  watch, one merge shall move each task once by its own step rule, without an
  agent turn. One close shall do the same with the close rule.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.3:** A failed read of one MR shall not
  delay the stored state or the workflow reaction of any other MR, including
  another MR on the same task. A close shall take effect from the closed MR
  alone.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.4:** After a GitLab rate-limit
  response, the pass shall start no further unwatched read for that workspace.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.5:** A linked MR shall be read only
  with the connection of its task's workspace, and only when its host matches
  that connection.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.6:** A pass shall read at most 50
  unwatched MRs, each merge request once however many tasks link it, with one
  request while its state is unchanged. With more than 50, every one shall be
  read before any is read a second time.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-001.7:** A merged or closed MR, and any MR
  of an archived task, shall cause no per-MR request. An MR with an automation
  switch enabled on an unarchived task keeps its current refresh.

### REQ-INTEGRATIONS-GITLAB-MR-REFRESH-002: Finished refresh watches

- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.1:** A refresh watch whose MR is
  merged or closed, or whose task is archived, shall cause no per-watch request.
  The record shall be kept, so unarchiving resumes it.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.2:** A reopened MR, or a new open MR
  on a watched branch, shall be picked up within one pass, including when it was
  reopened or created in GitLab with no push. A closed linked MR without a watch
  shall also be picked up when reopened.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.3:** Finding MRs for watches without a
  live MR shall cost requests per workspace and project, not per watch.
- **AC-INTEGRATIONS-GITLAB-MR-REFRESH-002.4:** The workspace watch list shall
  keep showing every watch.

## Out of scope

- Approval, pipeline and discussion freshness for unwatched MRs.
- GitLab webhooks and user-configurable polling limits.
- GitHub refresh behavior.
- Replaying an event lost to a restart after the state was stored.

## Implementation plans

- [GitLab linked MR refresh](../../../plans/gitlab-linked-mr-refresh/plan.md)
