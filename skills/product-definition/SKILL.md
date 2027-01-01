---
name: product-definition
description: Define the agreed capabilities, the MVP boundary and the end-to-end product journeys that integration and milestone evaluation are judged against, recorded in product.md. Use during the product-definition stage of the project workflow.
---

# Product Definition

Use this skill for the `product-definition` stage of the project workflow.

## Inputs

- Approved `.engineering/project/brief.md`
- The control document `.engineering/project/workflow.md`
- The template `project-workflow-templates/product.md`

## Procedure

1. Confirm the brief is approved and read it. Treat its outcomes and non-goals as the filter for every capability discussed.
2. Classify each agreed capability as MVP, next, later or excluded, and state the reason or dependency for its classification.
3. Define the MVP boundary: the smallest coherent slice that delivers user value. State what is included and what is deferred or excluded.
4. Define the end-to-end MVP product journeys. These are the product-level acceptance scenarios that integration and milestone evaluation are judged against.
5. Discuss and challenge the scope with the user. Prefer a useful MVP early over a complete first version.
6. Record the agreed content in `.engineering/project/product.md`, created from `project-workflow-templates/product.md`.
7. Set the stage to `awaiting_approval` and present the product definition.

## Gate

Explicit human approval of `product.md`, including the MVP boundary and the product journeys. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, set the stage to `approved`, advance `Current stage` to the next stage in the protocol order, and stop.
