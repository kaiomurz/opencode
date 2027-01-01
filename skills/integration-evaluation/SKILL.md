---
name: integration-evaluation
description: Demonstrate the integrated milestone outcome against the milestone scenarios and product journeys, check for regressions, and record evidence, unmet criteria and accepted exceptions in evaluations/<milestone>.md. Use during the integration-evaluation stage of the project workflow.
---

# Integration Evaluation

Use this skill for the `integration-evaluation` stage of the project workflow.

## Inputs

- The milestone acceptance scenarios in `.engineering/project/roadmap.md` and the product journeys in `.engineering/project/product.md`
- The available feature evidence, ticket, Git state, pull request and checks
- The template `project-workflow-templates/evaluation.md`

## Procedure

1. Read the milestone scenarios and the product journeys. Take the defined scenarios as fixed and do not change them silently.
2. Exercise the integrated result end to end against each scenario, and check for regressions in earlier functionality.
3. Distinguish implemented, verified, integrated and released work. A finished feature workflow alone establishes neither merge nor release.
4. Record the actual evidence, with the exact methods and outcomes, in `.engineering/project/evaluations/<milestone>.md`, created from `project-workflow-templates/evaluation.md`, and link it from the control document.
5. Never record a milestone complete on the strength of closed tickets alone. Demonstrate the integrated outcome.
6. Record failures, blocked checks and unmet criteria with the route to rework. Record an exception only with an explicit human decision that accepts it.
7. Report unavailable or skipped checks as such. Local checks are not remote CI, and no remote result is claimed from a local one.

## Gate

The acceptance criteria are satisfied, or an explicit documented human decision accepts the listed exceptions. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On a satisfied gate, set the stage to `completed`, advance `Current stage` to the next stage in the protocol order, and stop.
