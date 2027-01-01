---
name: backlog-management
description: Create approved, ordered tickets for the immediate milestone, in GitHub Issues or in backlog.md when tracking is local, under one authoritative backlog with an approved migration for any tracker change. Use during the backlog-management stage of the project workflow.
---

# Backlog Management

Use this skill for the `backlog-management` stage of the project workflow.

## Inputs

- Approved `.engineering/project/roadmap.md`, `.engineering/project/product.md` and `.engineering/project/architecture.md`
- The tracking choice in `.engineering/project/workflow.md`
- The template `project-workflow-templates/backlog.md` when tracking is local

## Procedure

1. Confirm the tracking choice: GitHub, local, or decided later. Record `decided later` until it is decided, and revisit a deferred choice before creating the backlog.
2. Maintain one authoritative backlog. Use GitHub Issues and milestones when tracking is GitHub, and `backlog.md` when tracking is local. Never keep a second backlog. Changing trackers requires an explicitly approved migration, and an outage never authorises a second backlog.
3. Request authorisation for a remote repository at backlog time, the first point where a remote is needed. Check for existing issues before publishing approved tickets, verify remote changes and avoid duplicates on retries.
4. Make every ready ticket carry a clear purpose, bounded scope, exclusions, measurable acceptance criteria, a verification method, references and satisfied dependencies. Keep it small enough to implement and review independently.
5. Prefer tickets that deliver a working, demonstrable improvement across the necessary parts of the application. Give technical investigations and infrastructure work explicit outcomes too.
6. Use the `T01` identifier form for local tickets, and reference one from a feature request as `local T01`. GitHub issues keep their own numbers.
7. Order the tickets for the immediate milestone. Leave the next milestone as an outline.
8. When tracking is local, record the tickets in `.engineering/project/backlog.md`, created from `project-workflow-templates/backlog.md`. Set the stage to `awaiting_approval` and present the ordered tickets.

## Gate

Explicit human approval of the ordered tickets. This stage is where a remote repository is authorised. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, set the stage to `approved`, advance `Current stage` to the next stage in the protocol order, and stop.
