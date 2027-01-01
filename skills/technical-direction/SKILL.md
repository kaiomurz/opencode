---
name: technical-direction
description: Recommend the technical direction and the technology stack after the scope is discussed, with the current, MVP and target architecture, deployment, significant decisions and deferred decisions, recorded in architecture.md. Use during the technical-direction stage of the project workflow.
---

# Technical Direction

Use this skill for the `technical-direction` stage of the project workflow.

## Inputs

- Approved `.engineering/project/brief.md` and `.engineering/project/product.md`
- Existing tooling, conventions and working code in the repository
- The template `project-workflow-templates/architecture.md`

## Procedure

1. Establish the base language from the repository rather than choosing it. Recommend the remaining technology only after the scope has been discussed.
2. Explain each recommendation with its evidence, benefits, costs, consequences and the alternatives considered. A recommendation to keep the current approach is valid.
3. Describe the current architecture, including the parts that already work, then the MVP architecture and the target architecture. They may differ; the MVP can be smaller than the target.
4. Describe the deployment and distribution method for the MVP and the target.
5. Record the significant decisions in `.engineering/project/architecture.md`, each with its context, rationale and consequences. This file holds the decision detail; the control document's decision log records the decision and links to it.
6. Record deferred decisions with why they can wait, the current limitation, the condition to revisit and the likely migration work.
7. Consider an early working end-to-end version when it would expose risks before the MVP.
8. Create the file from `project-workflow-templates/architecture.md`, set the stage to `awaiting_approval` and present the direction.

## Gate

Explicit human approval of `architecture.md` and the technology recommendation. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, set the stage to `approved`, advance `Current stage` to the next stage in the protocol order, and stop.
