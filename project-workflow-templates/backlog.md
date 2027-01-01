# Backlog: {{project-id}}

- Project workflow: `workflow.md`
- Tracking: local. When tracking is GitHub, GitHub Issues and milestones own the tickets and this file is not used.
- Authority rule: one authoritative backlog. `backlog.md` is authoritative only while tracking is local. Changing trackers requires an explicitly approved migration, and an outage never authorises a second backlog.

## Ticket identifiers

Local tickets use a `T01` style identifier: the letter `T` and two digits, assigned in order. Reference one from a feature request as `local T01`. GitHub issues keep their own numbers.

## Ticket states

`ready`, `in progress`, `blocked`, `done`, `dropped`.

## Tickets

Ordered for delivery. The immediate milestone first.

| Ticket | Purpose | Scope | Exclusions | Acceptance criteria | Verification method | References | Depends on | State |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| {{T01}} | {{the outcome it delivers}} | {{bounded scope}} | {{explicitly not covered}} | {{measurable criteria}} | {{automated check or manual assessment}} | {{documents, decisions or issues}} | {{ticket or dependency, or none}} | {{ready}} |

## Change notes

- {{none, or an amendment and the approval that authorised it}}
