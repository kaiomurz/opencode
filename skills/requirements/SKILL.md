---
name: requirements
description: Produce a clear requirements specification with stable requirement IDs, scope, constraints, acceptance criteria, exclusions and open questions, either standalone or as stage 1 of the feature workflow.
---

# Requirements

Use this skill when the user needs a requirements specification. It works standalone in any workflow or as stage 1 (`requirements`) of the feature workflow.

## Inputs

Standalone inputs:

- The feature or problem description and current user discussion
- Relevant project files such as code, tests, configuration and documentation
- Any existing specification when revising it
- The global template `~/.config/opencode/feature-workflow-templates/spec.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md` (control document)
- Existing `.engineering/changes/<feature-id>/spec.md` when resuming or revising

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature` or `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `requirements` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Explain your understanding of the issue or request in your own words before asking detailed questions or proposing a specification.
3. Inspect relevant code, tests, interfaces and project constraints. Do not assume repository structure or behaviour that you have not checked.
4. Elicit requirements interactively with the user. Ask clarifying questions one at a time and present recommendations as numbered choices. Do not assume an answer; resolve ambiguity before finalising. Cover:
   - Problem, goal and intended users or callers
   - Functional behaviours with stable IDs `R1`, `R2`, ...
   - Scope and explicit exclusions
   - Technical, compatibility, security, data and delivery constraints
   - Non-functional requirements with IDs `NFR1`, ... and measurable targets where possible
   - Acceptance criteria `AC1`, ... linked to requirement IDs
   - Open questions; each must be resolved or explicitly accepted by the user before treating the specification as final
5. Do not invent user decisions. If the user has not decided, keep the item as an open question and explain why it matters.
6. Create or update the specification from the template or an equivalent structure. Keep requirement IDs stable across revisions; never renumber existing IDs. Note revisions in change notes and keep detailed discussion in the specification.
7. In standalone mode, write the specification where the user asks, or present it in the conversation when no file location is requested. Ask for review and iterate until the user accepts it. Do not update workflow stages or create feature-workflow artifacts.
8. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 1 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and current branch match `workflow.md`. If they differ, stop and resolve the discrepancy with the user before making changes. Confirm `Current stage` is `requirements`; if it is not, stop and follow the protocol's current stage instead.
2. If `requirements` was `pending`, set it to `in_progress` and update `workflow.md`. If resuming, read the existing `spec.md` and workflow handoff first.
3. Write the specification to `.engineering/changes/<feature-id>/spec.md`. Update `workflow.md` after meaningful progress and before ending a session: current task, next action, blockers and handoff summary. Keep checklist and stage detail statuses identical.
4. When the specification is ready, set the requirements stage to `awaiting_approval`, set the next action to "Ask the user to approve `spec.md`", update the handoff, present a concise summary including unresolved risks or open questions, and ask for explicit approval.
5. Do not treat file creation, silence or an agent assertion as approval. If the user requests changes, set the stage back to `in_progress`, revise `spec.md`, and ask again.
6. Only when the user explicitly approves:
   - Append an approval-ledger entry with stage `requirements`, the explicit decision, a short evidence note and the date only if known.
   - Set the requirements stage status to `approved`.
   - Set `implementation-planning` to `pending` and set `Current stage` to `implementation-planning`. Keep `Overall status` `in_progress`.
   - Update next action and handoff summary for a fresh session, then stop. Do not load or begin `implementation-planning` in this session.

## Completion checks

- The specification contains stable requirements, scope, constraints, non-functional requirements, acceptance criteria, exclusions and open questions.
- Open questions are resolved or explicitly accepted.
- In standalone mode, the user has reviewed the specification and no workflow state was changed.
- In feature-workflow mode, the approval ledger contains the user's explicit approval if approved, `workflow.md` has one consistent current stage, and the next stage is not started.

## Failure handling

- If important ambiguity cannot be resolved, keep the question visible. In feature-workflow mode, keep the stage `in_progress` or set it to `blocked` with the exact question and what unblocks it.
- If requirements conflict or cannot be met under project constraints, explain the conflict and ask the user to choose; do not silently choose.
- In feature-workflow mode, if repository or branch verification fails, stop and report the discrepancy; do not create or switch branches during requirements.
- If a previously approved specification must be revised, follow the workflow's approval-invalidation rules when in feature-workflow mode, or ask the user to re-confirm the revised specification in standalone mode.
