# Backlog: opencode

- Project workflow: `workflow.md`
- Tracking: local. When tracking is GitHub, GitHub Issues and milestones own the tickets and this file is not used.
- Authority rule: one authoritative backlog. `backlog.md` is authoritative only while tracking is local. Changing trackers requires an explicitly approved migration, and an outage never authorises a second backlog.

## Ticket identifiers

Local tickets use a `T01` style identifier: the letter `T` and two digits, assigned in order. Reference one from a feature request as `local T01`. GitHub issues keep their own numbers.

## Tickets

| Ticket | Description | References | Depends on |
| --- | --- | --- | --- |
| T01 | Remove secret and artifact paths from Git tracking without deleting local files | M1 | none |
| T02 | Verify and extend `.gitignore` for secrets, backups and OS files | M1 | none |
| T03 | Purge secret and artifact paths from all Git history and force-push with lease | M1 | T01, T02 |
| T04 | Rotate the API key that may exist in old commits | M1 | none |

## Change notes

- 2027-01-02 — Backlog simplified to Ticket, Description, References and Depends on columns.
