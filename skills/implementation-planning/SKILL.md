---
name: implementation-planning
description: Turn a specification or requirements into an actionable implementation plan with task IDs, dependencies, risks, affected modules and per-task verification, either standalone or as stage 2 of the feature workflow.
---

# Implementation Planning

Use this skill when the user needs an implementation plan. It works standalone in any workflow or as stage 2 (`implementation-planning`) of the feature workflow.

## Inputs

Standalone inputs:

- The specification, requirements or agreed outcome
- Relevant project code, tests, module boundaries and build/test configuration
- Any existing plan when revising it
- The global template `~/.config/opencode/feature-workflow-templates/plan.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- Approved `.engineering/changes/<feature-id>/spec.md`
- Existing `.engineering/changes/<feature-id>/plan.md` when resuming or revising

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `implementation-planning` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Explain your understanding of the issue or requested change in your own words before proposing an implementation plan.
3. Inspect the relevant codebase to identify affected modules, interfaces, data flow, existing tests and constraints. Do not plan edits to unverified files.
4. Use the approved specification or agreed requirements. If the specification is ambiguous or incomplete, ask clarifying questions one at a time and present recommendations as numbered choices. Do not assume scope or silently edit the specification.
5. Design the implementation interactively with the user where choices matter. Ask unresolved design questions one at a time with numbered recommendations. Keep the design within the agreed scope; do not add unrequested features, abstractions, dependencies or refactors.
6. Decompose the work into small, ordered tasks with stable IDs `T1`, `T2`, ... For each task record:
   - Description of the change
   - Dependencies on other task IDs
   - Affected modules or files
   - Per-task verification method and expected result
   - Initial status `pending`
7. Record risks and mitigations, affected modules, a verification plan covering applicable local checks, and any open questions or dependencies.
8. Create or update the plan from the template or an equivalent structure. Keep task IDs stable across revisions and keep detailed design discussion in the plan. Present the plan for explicit approval only after there is a shared understanding of the request.
9. In standalone mode, write the plan where the user asks, or present it in the conversation when no file location is requested. Ask for review and iterate until the user accepts it. Do not update workflow stages or create feature-workflow artifacts.
10. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 2 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and current branch match `workflow.md`. If they differ, stop and resolve the discrepancy with the user. Confirm `Current stage` is `implementation-planning`.
2. Confirm `spec.md` is approved with a recorded explicit approval. If it is not, stop and return to the requirements stage through the workflow protocol.
3. If the stage was `pending`, set it to `in_progress` and update `workflow.md`.
4. Write the plan to `.engineering/changes/<feature-id>/plan.md`. Update `workflow.md` after meaningful progress and before ending a session.
5. When the plan is ready, set the stage to `awaiting_approval`, set the next action to "Ask the user to approve `plan.md`", present a concise summary of approach, tasks, risks and verification, and ask for explicit approval.
6. If the user requests changes, set the stage back to `in_progress`, revise `plan.md`, and ask again. File creation is not approval.
7. Only when the user explicitly approves:
   - Append an approval-ledger entry with stage `implementation-planning`, the explicit decision, a short evidence note and the date only if known.
   - Set the implementation-planning stage status to `approved`.
   - Set `evaluation-design` to `pending` and `Current stage` to `evaluation-design`.
   - Update next action and handoff summary for a fresh session, then stop. Do not load or begin `evaluation-design`.

## Completion checks

- Every agreed requirement is covered by tasks or explicitly handled by scope.
- Tasks have IDs, dependencies, affected modules and per-task verification.
- Risks and required local verification checks are recorded.
- In standalone mode, the user has reviewed the plan and no workflow state was changed.
- In feature-workflow mode, the approval ledger contains explicit approval if approved, and the next stage is not started.

## Failure handling

- If the specification is ambiguous, contradictory or infeasible, do not edit it silently. In feature-workflow mode, explain the issue and route a revision to `requirements` with invalidation of dependent approvals; in standalone mode, ask the user to clarify or revise the specification.
- If design choices require user input, keep the work in progress or blocked with focused questions and options; do not assume.
- In feature-workflow mode, if the branch or repository does not match `workflow.md`, stop and resolve the discrepancy with the user.
- If an approved plan is revised later, follow the workflow protocol when in feature-workflow mode, or ask the user to re-confirm affected criteria and work in standalone mode; never silently alter approved scope.
