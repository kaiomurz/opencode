# Evaluation: {{milestone}}

- Milestone: {{milestone name}}
- Project workflow: `workflow.md`
- Roadmap: `roadmap.md`
- Product definition: `product.md`
- Recorded: {{date if known, otherwise "not recorded"}}

Record only actual evidence. Never mark a scenario demonstrated before it ran, and never claim a remote check from a local result.

## Scope

- Linked requirement IDs: {{requirement IDs from the project documents, or the scenario IDs they map to}}
- Product journeys covered: {{PJ identifiers from `product.md`}}
- Milestone scenarios covered: {{MS identifiers from `roadmap.md`}}

## Scenarios and outcomes

| Scenario ID | Linked requirement IDs | Scenario | Expected outcome | Actual observation / evidence | Outcome | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| {{MS1}} | {{requirement IDs}} | {{scenario}} | {{expected}} | {{actual evidence}} | {{pass | fail | blocked | not run}} | {{notes or unmet details}} |

## Demonstrated outcome

{{The integrated result for this milestone and the evidence that demonstrates it. Closed tickets alone never establish completion.}}

## Unmet criteria

- {{none, or the criterion, the failure details and the route to rework}}

## Accepted exceptions

- {{none, or the exception, its reason and the explicit human decision that accepted it}}

## Remaining work, limitations and technical debt

- {{none, or the item and how it is tracked}}
