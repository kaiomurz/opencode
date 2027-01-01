---
name: milestone-review
description: Demonstrate the intended milestone outcome, review remaining work, limitations, technical debt and release readiness, and record the outcome and milestone status. Use during the milestone-review stage of the project workflow, which runs alone only when it does not coincide with the reassessment.
---

# Milestone Review

Use this skill for the `milestone-review` stage of the project workflow.

## Inputs

- The milestone acceptance scenarios in `.engineering/project/roadmap.md`
- The evaluation evidence in `.engineering/project/evaluations/<milestone>.md`
- The control document `.engineering/project/workflow.md`

## Procedure

1. Confirm the intended milestone outcome is demonstrated against its acceptance scenarios. Closed tickets alone never establish completion.
2. Review the remaining work, the limitations, the technical debt and the release readiness, and record them in `.engineering/project/evaluations/<milestone>.md`.
3. Record the milestone outcome and set the current milestone and its status in the control document.
4. When this stage coincides with the reassessment, do not run it separately: the milestone gate folds into that stage, with the milestone named explicitly.
5. Reaching the MVP triggers a review. The user can then continue development, pause or enter maintenance, and can resume development later. The project has no `completed` or `archived` state and no closeout.

## Gate

A demonstrated outcome, with explicit human approval of milestone completion. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. When the gate is satisfied, set the stage to `completed`, advance `Current stage` to the next stage in the protocol order, and stop.
