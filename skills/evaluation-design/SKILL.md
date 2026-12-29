---
name: evaluation-design
description: Define measurable acceptance scenarios with positive, negative and boundary cases mapped to requirements, either standalone or as stage 3 of the feature workflow.
---

# Evaluation Design

Use this skill when the user needs acceptance scenarios or evaluation criteria. It works standalone in any workflow or as stage 3 (`evaluation-design`) of the feature workflow.

## Inputs

Standalone inputs:

- Requirements, acceptance criteria or a specification
- The implementation plan or scope when available
- Relevant local test setup, fixtures, scripts and configuration
- Any existing evaluation design when revising it
- The global template `~/.config/opencode/feature-workflow-templates/evals.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- Approved `.engineering/changes/<feature-id>/spec.md`
- Approved `.engineering/changes/<feature-id>/plan.md`
- Existing `.engineering/changes/<feature-id>/evals.md` when resuming or revising

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `evaluation-design` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Explain your understanding of the issue and evaluation goal in your own words before proposing scenarios.
3. Map every acceptance criterion and requirement ID to measurable scenarios. Include positive cases, negative/failure cases and boundary cases. Cover failure paths as well as happy paths.
4. For each scenario define a stable ID `E1`, `E2`, ..., linked requirement IDs, type, setup/input, action, observable expected result, method and evidence to record. Choose automated tests, manual checks or metrics appropriately; define measurable thresholds for metrics.
5. Check for uncovered requirements. If a requirement cannot be measured as written, ask clarifying questions one at a time and present recommendations as numbered choices; either refine the scenario or recommend a specification revision. Do not assume or quietly ignore it.
6. Do not pre-fill outcomes or evidence in the evaluation design; actual results belong in results documentation after execution. Do not silently change agreed criteria after implementation starts.
7. Create or update the evaluation design from the template or an equivalent structure, keeping IDs stable.
8. In standalone mode, write the design where the user asks, or present it in the conversation when no file location is requested. Ask for review and iterate until the user accepts it. Do not update workflow stages or create feature-workflow artifacts.
9. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 3 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and current branch match `workflow.md`. If they differ, stop and resolve the discrepancy with the user. Confirm `Current stage` is `evaluation-design`.
2. Confirm `spec.md` and `plan.md` are approved with explicit approval entries. If not, stop and follow the workflow protocol.
3. If the stage was `pending`, set it to `in_progress` and update `workflow.md`.
4. Write the evaluation design to `.engineering/changes/<feature-id>/evals.md`. Update `workflow.md` after meaningful progress.
5. When ready, set the stage to `awaiting_approval`, set the next action to "Ask the user to approve `evals.md`", present a concise coverage summary and ask for explicit approval.
6. If the user requests changes, set the stage back to `in_progress`, revise `evals.md`, and ask again. File creation is not approval.
7. Only when the user explicitly approves:
   - Append an approval-ledger entry with stage `evaluation-design`, the explicit decision, a short evidence note and the date only if known.
   - Set the evaluation-design stage status to `approved`.
   - Set `implementation` to `pending` and `Current stage` to `implementation`.
   - Update next action and handoff summary for a fresh session, then stop. Do not load or begin `implementation`.

## Completion checks

- Every requirement and acceptance criterion maps to at least one measurable scenario.
- Positive, negative and boundary scenarios are included where relevant.
- Each scenario has a method and expected evidence.
- In standalone mode, the user has reviewed the design and no workflow state was changed.
- In feature-workflow mode, the approval ledger contains explicit approval if approved, and the next stage is not started.

## Failure handling

- If requirements are not covered or are not measurable, ask the user and refine the design. In feature-workflow mode, keep the stage `in_progress` or `blocked` and route any specification change through `requirements` with explicit re-approval and invalidation of dependent approvals.
- If local test tooling cannot support a planned method, record the limitation and agree a feasible manual check or metric with the user; do not claim unexecuted automation.
- If criteria need revision after implementation starts, require explicit human approval, record the reason, and re-run affected scenarios/results. Never change criteria silently.
- In feature-workflow mode, if branch or repository verification fails, stop and resolve the discrepancy before changing artifacts.
