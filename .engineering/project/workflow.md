# Project Workflow: opencode

**Resume in a fresh session:** `/project-resume opencode`

## Control metadata

- Project ID: `opencode`
- Project name: OpenCode Config Resources
- Original description: OpenCode resource repository of skills, commands, templates and guidelines that is cloned as the global OpenCode configuration directory.
- Created: 2027-01-02 (project workflow introduced retroactively for the existing repository)
- Repository path: /Users/kaiomurz/.config/opencode
- Repository identity: https://github.com/kaiomurz/opencode.git
- Base branch: main (confirmed by inspection)
- Documentation branch: none
- Tracking: local
- Base language: Markdown (repository content); JSON for OpenCode configuration
- Lifecycle state: developing
- Current milestone: M1
- Milestone status: not started
- Delivery-cycle stage: not started
- Ticket reference: none
- Feature reference: none
- Overall status: in_progress
- Current stage: project-discovery

## Stage checklist

Use only the statuses `pending`, `in_progress`, `awaiting_approval`, `approved`, `completed`, `failed` and `blocked`. Initialisation shares one session with `project-discovery` and is not a separate stage.

### Defining stages

| Order | Stage | Skill | Artifact | Status |
| --- | --- | --- | --- | --- |
| 1 | project-discovery | `project-discovery` | `brief.md` | in_progress |
| 2 | product-definition | `product-definition` | `product.md` | pending |
| 3 | technical-direction | `technical-direction` | `architecture.md` | pending |
| 4 | project-roadmap | `project-roadmap` | `roadmap.md` | pending |
| 5 | backlog-management | `backlog-management` | `backlog.md`, or approved remote tickets | pending |

### Delivery-cycle stages

| Order | Stage | Skill | Artifact | Status |
| --- | --- | --- | --- | --- |
| 6 | ticket-selection | `ticket-selection` | the selected ticket | pending |
| 7 | feature-delivery | the existing `/feature` workflow | the feature control document and its evidence | pending |
| 8 | integration-evaluation | `integration-evaluation` | `evaluations/<milestone>.md` | pending |
| 9 | project-reassessment | `project-reassessment` | amendments to the project documents | pending |
| 10 | milestone-review | `milestone-review` | the milestone outcome, recorded in `evaluations/<milestone>.md` | pending |

## Stage details

### 1. project-discovery

- Skill: `project-discovery`
- Status: in_progress
- Required inputs: the project request; existing code, documentation and Git state; this workflow
- Expected output: `brief.md` with the problem, users, use cases, desired outcomes, success measures, constraints, assumptions, non-goals and open questions
- Completion criteria: the brief is complete enough to define the product and to judge later proposals against it
- Gate: explicit human approval of the brief

### 2. product-definition

- Skill: `product-definition`
- Status: pending
- Required inputs: approved `brief.md`; this workflow
- Expected output: `product.md` with capabilities classified as MVP, next, later or excluded, and the end-to-end MVP product journeys
- Completion criteria: the MVP boundary is explicit and the product journeys are stated and testable
- Gate: explicit human approval of the product definition, including the MVP boundary and the product journeys

### 3. technical-direction

- Skill: `technical-direction`
- Status: pending
- Required inputs: approved `brief.md`; approved `product.md`; the repository's existing tooling and conventions; this workflow
- Expected output: `architecture.md` with the current, MVP and target architecture and deployment, and the significant decisions with their rationale
- Completion criteria: the base language is taken from the repository, the remaining technology is recommended after the scope is discussed, and deferred decisions state why they can wait and what would trigger a revisit
- Gate: explicit human approval of the technical direction and the technology recommendation

### 4. project-roadmap

- Skill: `project-roadmap`
- Status: pending
- Required inputs: approved `product.md`; approved `architecture.md`; this workflow
- Expected output: `roadmap.md` with ordered milestones, each stating its user value, dependencies, risks, exclusions and milestone acceptance scenarios
- Completion criteria: milestone intent is complete and each milestone can be demonstrated against its scenarios
- Gate: explicit human approval of the milestone sequence and its acceptance scenarios

### 5. backlog-management

- Skill: `backlog-management`
- Status: pending
- Required inputs: approved `roadmap.md`; approved `product.md`; approved `architecture.md`; the recorded tracking choice; this workflow
- Expected output: approved, ordered tickets for the immediate milestone, in GitHub Issues or in `backlog.md` when tracking locally
- Completion criteria: every ticket has a clear description, plus references and dependencies when they exist
- Gate: explicit human approval of the ordered tickets; this is the point where a remote repository is authorised, after a check for existing issues

### 6. ticket-selection

- Skill: `ticket-selection`
- Status: pending
- Required inputs: the approved backlog; the approved milestone scenarios; this workflow
- Expected output: a recommended ticket with its priority, dependencies and contribution to the milestone
- Completion criteria: the recommendation is justified against the milestone, or the blocking dependency is named when no ticket is ready
- Gate: explicit human approval of the selected ticket; a later scope change to the approved ticket requires fresh approval

### 7. feature-delivery

- Skill: the existing `/feature` workflow
- Status: pending
- Required inputs: the selected ticket; the approved project documents; the ticket reference recorded in the feature control document
- Expected output: implementation with verification and evaluation evidence, held in the feature artifacts
- Completion criteria: implementation is complete with verification and evaluation evidence; `/feature` owns the progress and the project document is reconciled when this workflow resumes
- Gate: evidence of completed implementation; a finished feature workflow alone establishes neither merge nor release

### 8. integration-evaluation

- Skill: `integration-evaluation`
- Status: pending
- Required inputs: the milestone scenario set from `roadmap.md`; the product journeys from `product.md`; available feature evidence; this workflow
- Expected output: `evaluations/<milestone>.md` with the demonstrated outcome, the unmet criteria and any accepted exception
- Completion criteria: the integrated outcome is demonstrated and regressions are checked; closed tickets alone never establish completion
- Gate: criteria satisfied, or an explicit documented human decision that accepts the listed exceptions

### 9. project-reassessment

- Skill: `project-reassessment`
- Status: pending
- Required inputs: the current project documents; the outstanding ideas; the recent ticket and evaluation evidence; this workflow
- Expected output: reviewed ideas and, where justified, proposed amendments to the project documents, tickets or evaluations
- Completion criteria: the relevant ideas are reviewed on the four triggers and any proposed amendment states its effect on related documents, tickets and evaluations
- Gate: explicit human approval of any proposed amendment; when the milestone gate coincides, the milestone is named and its gate folds into this stage

### 10. milestone-review

- Skill: `milestone-review`
- Status: pending
- Required inputs: the milestone scenarios; the evaluation evidence; the remaining work, limitations and technical debt; this workflow
- Expected output: the milestone outcome and the release-readiness assessment, recorded in `evaluations/<milestone>.md`
- Completion criteria: the intended outcome is demonstrated, and remaining work, limitations and technical debt are stated
- Gate: demonstrated outcome with explicit human approval of milestone completion; this stage runs alone only when it does not coincide with the reassessment

## Approval ledger

Record only actual explicit human decisions. File creation, agent assertions and silence are not approval.

| Stage | Explicit decision | Evidence or short note | Date (only if known) |
| --- | --- | --- | --- |
| none recorded | — | — | — |

## Pending decisions

- License choice: No license chosen yet; MIT is a candidate.
- Repository cleanup: authorisation for history purge and force-push with lease, and rotation of the API key that may exist in old commits.
- Deferred decisions recorded in `architecture.md`; ideas recorded in `ideas.md`.

## Evidence links

- Brief: `brief.md`
- Product definition: `product.md`
- Technical direction: `architecture.md`
- Roadmap: `roadmap.md`
- Local backlog: `backlog.md`
- Decisions: recorded in the decision log below; significant technical decisions and their rationale are held in `architecture.md`
- Evaluations: `evaluations/<milestone>.md` (created when integration or milestone evidence exists)
- Feature artifacts: `.engineering/changes/<feature-id>/` (owned by the feature workflow)

## Current session handoff

- Current task: Project workflow documents were drafted from existing repository work (skills, commands, templates and Git history). No stage gate has been approved.
- Next concrete action: Review and approve or revise `brief.md`, then set `project-discovery` to `approved` and advance `Current stage` to `product-definition`.
- Blockers: none
- Handoff summary: The repository existed before the project workflow was introduced. Draft artifacts exist for the defining stages ahead of their gates and must be reviewed against the real repository content; none are approved. Tracking is local. The repository is a simple OpenCode configuration repo cloned as `~/.config/opencode`.

## Decision log

- 2026-12-16 — Initial repository created with guidelines and review command.
- 2026-12-29 — Feature workflow, skills and templates added.
- 2027-01-01 — Project workflow skill, commands and templates added.
- 2027-01-02 — Project workflow introduced retroactively for the existing repository; defining artifacts drafted from existing repository work. No approvals inferred.
- 2027-01-02 — Direction simplified to a simple cloneable OpenCode configuration repository; earlier distribution, configuration merge and multi-product ideas are rejected.
- 2027-01-02 — Ideas file simplified to a numbered list; rejected ideas and ideas moved to the backlog are removed from `ideas.md`.
- 2027-01-02 — Backlog simplified to Ticket, Description, References and Depends on columns; `/backlog` moves an idea into the backlog.
- 2027-01-02 — Ideas file changed from a bullet list to an ID and Description table.
