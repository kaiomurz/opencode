---
name: project-roadmap
description: Order the milestones with their intended user value, dependencies, risks, exclusions and milestone acceptance scenarios, recorded in roadmap.md, which owns milestone intent. Use during the project-roadmap stage of the project workflow.
---

# Project Roadmap

Use this skill for the `project-roadmap` stage of the project workflow.

## Inputs

- Approved `.engineering/project/product.md` and `.engineering/project/architecture.md`
- The control document `.engineering/project/workflow.md`
- The template `project-workflow-templates/roadmap.md`

## Procedure

1. Order the milestones that deliver the product definition. Each milestone states its intended outcome and user value, its dependencies, its risks and mitigation, and its exclusions.
2. Define the milestone acceptance scenarios. These are integrated, end-to-end scenarios for each milestone, aligned with the product journeys.
3. Keep the horizon detail: the current milestone is fully specified, the next milestone is an outline, later milestones are capabilities and objectives, and speculative work stays as discussed ideas only.
4. Identify important dependencies and risks across the whole roadmap early, and state why each item sits at its horizon.
5. Record milestone intent in `.engineering/project/roadmap.md`, created from `project-workflow-templates/roadmap.md`. The control document holds only the current milestone and its status; the tracker holds the tickets.
6. Set the stage to `awaiting_approval` and present the sequence.

## Gate

Explicit human approval of the milestone sequence and its acceptance scenarios. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, set the stage to `approved`, advance `Current stage` to the next stage in the protocol order, and stop.
