# Feature Workflow: {{feature-id}}

**Resume in a fresh session:** `/feature-resume {{feature-id}}`

## Control metadata

- Feature ID: `{{feature-id}}`
- Original description: {{original-description}}
- Created: {{date if known, otherwise "not recorded"}}
- Repository path: {{absolute project root path}}
- Repository identity: {{remote URL, local-only repository, or none}}
- Base branch: {{base branch if established, otherwise "not established"}}
- Feature branch: {{feature/<feature-id>, or "none (no-Git workflow)"}}
- Branch-creation decision: {{decision and short reason, including user confirmation when branch safeguards required it}}
- Overall status: {{pending | in_progress | awaiting_approval | approved | completed | failed | blocked}}
- Current stage: {{requirements | implementation-planning | evaluation-design | implementation | verification | evaluation | pr-handoff}}

## Stage checklist

| Order | Stage | Skill | Artifact | Status |
| --- | --- | --- | --- | --- |
| 1 | requirements | `requirements` | `spec.md` | pending |
| 2 | implementation-planning | `implementation-planning` | `plan.md` | pending |
| 3 | evaluation-design | `evaluation-design` | `evals.md` | pending |
| 4 | implementation | `implementation` | `plan.md` (task progress), `results.md` when results exist | pending |
| 5 | verification | `verification` | `results.md` | pending |
| 6 | evaluation | `evaluation` | `results.md` | pending |
| 7 | pr-handoff (optional) | `pr-handoff` | `handoff.md` or documented skip | pending |

## Stage details

### 1. requirements

- Skill: `requirements`
- Status: {{pending | in_progress | awaiting_approval | approved | failed | blocked}}
- Required inputs: feature description; relevant project code, tests and documentation; this workflow
- Expected output: `spec.md`
- Completion criteria: stable requirement IDs, scope, constraints, non-functional requirements, acceptance criteria, exclusions and resolved or explicitly accepted open questions
- Approval requirement: explicit human approval before planning starts

### 2. implementation-planning

- Skill: `implementation-planning`
- Status: {{pending | in_progress | awaiting_approval | approved | failed | blocked}}
- Required inputs: approved `spec.md`; relevant codebase; this workflow
- Expected output: `plan.md`
- Completion criteria: task IDs, dependencies, risks, affected modules and per-task verification covering the approved specification
- Approval requirement: explicit human approval before evaluation design or implementation starts

### 3. evaluation-design

- Skill: `evaluation-design`
- Status: {{pending | in_progress | awaiting_approval | approved | failed | blocked}}
- Required inputs: approved `spec.md`; approved `plan.md`; relevant test setup; this workflow
- Expected output: `evals.md`
- Completion criteria: measurable positive, negative and boundary scenarios mapped to requirement IDs, each with a chosen automated test, manual check or metric and expected evidence
- Approval requirement: explicit human approval; approved criteria must not change silently

### 4. implementation

- Skill: `implementation`
- Status: {{pending | in_progress | completed | failed | blocked}}
- Required inputs: approved `spec.md`; approved `plan.md`; approved `evals.md`; verified repository and branch matching this workflow
- Expected output: incremental code/test changes, updated task progress in `plan.md`, and verification/evaluation evidence in `results.md` when results exist
- Completion criteria: all planned tasks complete, changes recorded, and task-level evidence recorded
- Approval requirement: approved scope must not change silently; gate is complete tasks with evidence

### 5. verification

- Skill: `verification`
- Status: {{pending | in_progress | completed | failed | blocked}}
- Required inputs: approved `plan.md` checks; relevant specification and evaluation context; current changes; this workflow
- Expected output: exact commands and actual outcomes recorded in `results.md` and linked from this workflow
- Completion criteria: required local unit, integration, regression and static/build checks pass
- Approval requirement: gate is required checks passing; failures return to implementation with concrete findings

### 6. evaluation

- Skill: `evaluation`
- Status: {{pending | in_progress | completed | failed | blocked}}
- Required inputs: approved `evals.md`; approved `spec.md`; current implementation; verification evidence; this workflow
- Expected output: actual per-scenario evidence, outcomes and unmet criteria recorded in `results.md`
- Completion criteria: all acceptance criteria satisfied, or explicit documented human decision accepts listed exceptions
- Approval requirement: gate is criteria satisfaction or explicit documented exception decision; failures return to implementation or an approved specification revision

### 7. pr-handoff (optional)

- Skill: `pr-handoff`
- Status: {{pending | in_progress | completed | failed | blocked}}
- Required inputs: completed implementation, verification and evaluation evidence; final diff; this workflow
- Expected output: `handoff.md` with diff review, implementation summary, evidence, known limitations and PR description, or a documented user skip
- Completion criteria: handoff artifact complete or stage explicitly skipped
- Approval requirement: explicit user authorisation before any push or PR creation; never run CI/CD or deploy; after completion or explicit skip, offer confirmed closeout of the per-feature artifact directory

## Approval ledger

Record only actual explicit human decisions. File creation, agent assertions and silence are not approval.

| Stage | Explicit decision | Evidence or short note | Date (only if known) |
| --- | --- | --- | --- |
| none recorded | — | — | — |

## Current session handoff

- Current task: {{short description of the task in progress or next task}}
- Next concrete action: {{the single next action a fresh session should take}}
- Blockers: {{none, or concrete blocker and what unblocks it}}
- Handoff summary: {{concise context needed by a fresh session without past transcripts}}

## Evidence

- Specification: `spec.md` (created when the requirements stage produces it)
- Implementation plan: `plan.md` (created when the planning stage produces it)
- Evaluation design: `evals.md` (created when the evaluation-design stage produces it)
- Verification and evaluation results: `results.md` (created when results exist)
- PR handoff: `handoff.md` (optional; created only during PR handoff)

### Verification and evaluation commands and outcomes

- {{none yet, or artifact link and short summary of actual commands/outcomes}}

## Decision log

- {{date if known — short decision or change and reason; detailed discussions stay in the relevant artifact}}
