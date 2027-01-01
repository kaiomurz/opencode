---
name: project-reassessment
description: Review what changed and the outstanding ideas on the four triggers, recommend amendments to the project documents, tickets or evaluations, and fold the milestone completion gate when the two coincide. Use during the project-reassessment stage of the project workflow.
---

# Project Reassessment

Use this skill for the `project-reassessment` stage of the project workflow.

## Inputs

- The current project documents and the recorded ideas in `.engineering/project/ideas.md`
- Recent ticket and evaluation evidence, including `.engineering/project/evaluations/<milestone>.md`
- The control document `.engineering/project/workflow.md`

## Procedure

1. Review the relevant ideas on the four triggers: after a ticket, before milestone planning, on an architecture revision and on request. Review all outstanding ideas at milestone boundaries.
2. Recommend amendments only where the evidence justifies them. Explain the evidence, benefits, costs and consequences, and state explicitly that retaining the current approach is valid.
3. Assess the impact of every proposed amendment across the project documents, the tickets and the evaluations, and name the affected records before applying anything.
4. When the milestone completion gate coincides with this stage, name the milestone explicitly and fold its gate here. Do not run the milestone review separately in that case.
5. Preserve earlier decisions and their rationale. Approved documents are revised continuously; there is no formal reopening of stages and no automatic invalidation of downstream approvals.
6. Record agreed amendments and set the stage to `awaiting_approval` when a decision is pending.

## Gate

Explicit human approval of any proposed amendment. When the milestone gate is folded, the milestone completion gate also applies: a demonstrated outcome, with the milestone named. Record both decisions in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. When the gate is satisfied, set the stage to `completed`, advance `Current stage` to the next stage in the protocol order, and stop.
