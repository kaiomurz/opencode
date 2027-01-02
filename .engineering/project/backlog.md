# Backlog: opencode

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
| T01 | Remove secret and artifact paths from Git tracking without deleting local files | Untrack `github_token`, `service.json`, `opencode.json.bak.20261211184352` and `.DS_Store` files | Deleting local secret files; history rewrite | `git ls-files --error-unmatch` fails for every listed path; local token and service files still exist on disk | Run `git ls-files` checks and inspect local files | M1 | none | ready |
| T02 | Verify and extend `.gitignore` for secrets, backups and OS files | Add any missing ignore patterns for local secrets, backups and `.DS_Store` | Changing tracked application files | `.gitignore` covers all listed categories; backups and OS files do not appear in `git status` | Inspect `.gitignore` and run `git status --ignored` | M1 | none | ready |
| T03 | Purge secret and artifact paths from all Git history and force-push with lease | Rewrite history to remove listed paths, force-push with lease and verify | Regular pushes without lease; changing current working files | `git log --all --name-only` has no matches for the listed paths; remote history reflects the rewrite; local secret files remain untracked | Run `git log --all --name-only` search and inspect remote branch | M1 | T01, T02 | blocked |
| T04 | Rotate the API key that may exist in old commits | User rotates the previously exposed OpenCode API key and confirms completion | Storing the new key in the repository | User confirms rotation; no secret is written to tracked files | Manual confirmation | M1 | none | ready |

## Change notes

- none
