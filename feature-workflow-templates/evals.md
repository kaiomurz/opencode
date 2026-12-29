# Evaluation Design: {{feature-id}}

- Status: {{draft | awaiting_approval | approved}}
- Feature workflow: `workflow.md`
- Approved specification: `spec.md`
- Approved implementation plan: `plan.md`
- Approval rule: approved criteria must not change silently. Any revision requires explicit human approval and re-evaluation of affected scenarios.

## Evaluation approach

{{How acceptance will be demonstrated. Explain which checks are automated tests, manual checks or metrics and why.}}

## Requirement coverage

| Requirement ID | Acceptance criterion ID(s) | Scenario ID(s) |
| --- | --- | --- |
| R1 | AC1 | E1, E2 |

## Acceptance scenarios

Define measurable scenarios before implementation. Record actual execution outcomes and evidence in `results.md`, not in this table.

| Scenario ID | Requirement ID(s) | Type | Setup / input | Action | Expected result | Method | Evidence to record |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | R1 | positive | {{fixture, state or input}} | {{action}} | {{observable expected result}} | {{automated test, manual check or metric and command}} | {{test output, measurement or observation}} |
| E2 | R1 | negative | {{invalid input or failure condition}} | {{action}} | {{expected rejection or safe behaviour}} | {{method}} | {{evidence}} |
| E3 | R1 | boundary | {{edge value or limit}} | {{action}} | {{expected boundary behaviour}} | {{method}} | {{evidence}} |

## Metrics and thresholds

- {{metric, threshold and collection method, or none}}

## Uncovered or deferred criteria

- {{none, or requirement ID, reason and explicit user decision}}
