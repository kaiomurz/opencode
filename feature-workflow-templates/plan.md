# Implementation Plan: {{feature-id}}

- Status: {{draft | awaiting_approval | approved}}
- Feature workflow: `workflow.md`
- Approved specification: `spec.md`
- Specification approval reference: {{date or approval ledger note}}

## Design overview

{{Concise design decisions and how the implementation satisfies the approved specification. Detailed discussion belongs in this plan, not in workflow.md.}}

## Affected modules and files

| Module / path | Expected change |
| --- | --- |
| {{path}} | {{change}} |

## Tasks

Keep task IDs stable. Use task statuses `pending`, `in_progress`, `completed`, `failed`, `blocked`.

| Task ID | Description | Depends on | Affected modules / files | Per-task verification | Status | Changes / evidence |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | {{task}} | — | {{path}} | {{command or check and expected result}} | pending | {{none yet}} |

## Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| {{risk}} | {{impact}} | {{mitigation}} |

## Verification plan

List the local checks required after implementation. Do not include CI/CD deployment or GitHub Actions configuration as part of this workflow.

- {{check type, command or method, and expected outcome}}

## Open questions and dependencies

- {{none, or question/dependency and resolution needed before starting or continuing}}

## Change notes

- {{none, or approved plan revision and affected dependent stages}}
