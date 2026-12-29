# Results: {{feature-id}}

- Feature workflow: `workflow.md`
- Specification: `spec.md`
- Evaluation design: `evals.md`
- Plan: `plan.md`

Record only actual evidence. Never mark a check passed before it ran, and never claim remote CI results from local checks.

## Verification results

### {{check name or round}}

- Date (if known): {{date or "not recorded"}}
- Repository / branch / revision: {{observed values}}
- Command: `{{exact command}}`
- Environment: {{relevant local environment}}
- Outcome: {{pass | fail | blocked | not run}}
- Actual output or findings: {{concise actual result, exit status and key output}}
- Follow-up: {{none, or concrete rework route}}

## Evaluation results

| Scenario ID | Requirement ID(s) | Expected result | Actual observation / evidence | Outcome | Notes |
| --- | --- | --- | --- | --- | --- |
| {{E1}} | {{R1}} | {{expected}} | {{actual evidence}} | {{pass | fail | blocked}} | {{notes or unmet details}} |

## Unmet criteria and exceptions

- {{none, or criterion, failure details and route to rework or explicit documented human exception}}

## Summary

- Verification gate: {{not reached | pass | fail | blocked}}
- Evaluation gate: {{not reached | pass | fail | blocked | completed with documented exceptions}}
- Remaining limitations or risks: {{none or list}}
