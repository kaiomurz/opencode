# Roadmap: opencode

- Status: draft
- Project workflow: `workflow.md`
- Approved product definition: `product.md` (not yet approved)
- Approved architecture: `architecture.md` (not yet approved)
- Approval reference: not yet approved

Milestone intent lives here. The control document holds only the current milestone and its status, and the tracker holds the tickets.

## Milestones

| Milestone | Intended outcome and user value | Dependencies | Risks | Exclusions | Status |
| --- | --- | --- | --- | --- | --- |
| M1 | Repository is clean: secrets and local artifacts are untracked and ignored, history contains no secrets, and the exposed API key is rotated | none | Force-push disrupts existing clones; history rewrite must preserve working files; key rotation required | Resource content changes | not started |

## Milestone acceptance scenarios

| Scenario ID | Milestone | Scenario | Expected outcome | Verification |
| --- | --- | --- | --- | --- |
| MS1 | M1 | Inspect tracked files, history and ignore rules after cleanup | `git log --all --name-only` has no secret or backup paths; local secret files remain untracked on disk; `.gitignore` covers secrets, backups and `.DS_Store`; API key rotation is confirmed | Git command verification and manual confirmation |

## Horizon detail

| Horizon | Detail |
| --- | --- |
| Current milestone | M1: fully specified cleanup tickets in `backlog.md` |
| Next milestone | none planned |
| Later milestones | none planned |
| Speculative work | Rejected distribution ideas are held in `ideas.md` and are not planned |

## Change notes

- none
