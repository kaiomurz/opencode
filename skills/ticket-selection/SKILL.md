---
name: ticket-selection
description: Recommend the next ready ticket with its priority, dependencies and contribution to the milestone, handle a ticket scope change, and handle an empty ready queue. Use during the ticket-selection stage of the project workflow.
---

# Ticket Selection

Use this skill for the `ticket-selection` stage of the project workflow.

## Inputs

- The approved backlog, in GitHub Issues or in `.engineering/project/backlog.md`
- The approved milestone scenarios in `.engineering/project/roadmap.md`
- The control document `.engineering/project/workflow.md`

## Procedure

1. Confirm the backlog is approved and read it with the milestone scenarios.
2. Recommend one ready ticket and explain its priority, its dependencies and how it contributes to the milestone.
3. When no ticket is ready, identify the blocking dependency and recommend resolving it, or report that the milestone needs revision instead of inventing work.
4. A scope change to an approved ticket requires fresh approval before the ticket is amended. State the change, its reason and its effect on the milestone criteria, then obtain approval.
5. Record the selected ticket reference, the delivery-cycle stage and the feature reference in `.engineering/project/workflow.md`.
6. Set the stage to `awaiting_approval` and present the recommendation.

## Gate

Explicit human approval of the selected ticket. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, record the ticket reference and point the next action at starting the feature workflow with `/feature` and that reference, then stop.
