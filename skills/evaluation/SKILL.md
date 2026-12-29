---
name: evaluation
description: Execute defined acceptance scenarios, record actual evidence and unmet criteria, and route failures or documented exceptions without silently changing criteria, either standalone or as stage 6 of the feature workflow.
---

# Evaluation

Use this skill when the user needs acceptance criteria evaluated against an implementation. It works standalone in any workflow or as stage 6 (`evaluation`) of the feature workflow.

## Inputs

Standalone inputs:

- The defined evaluation scenarios or acceptance criteria
- The specification or requirements as needed
- Current implementation, tests and local tools required by the scenarios
- Existing results documentation when adding outcomes
- The global template `~/.config/opencode/feature-workflow-templates/results.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- Approved `.engineering/changes/<feature-id>/evals.md`
- Approved `.engineering/changes/<feature-id>/spec.md` as needed
- `.engineering/changes/<feature-id>/results.md`

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `evaluation` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Execute every acceptance scenario defined in the evaluation design or agreed criteria: automated tests, manual checks or metrics. Do not redesign, add or weaken criteria during execution.
3. Record actual observations and evidence for each scenario in results documentation, including pass/fail, unmet criteria and any blocked checks. Never pre-fill or infer results.
4. Do not edit application code as part of evaluation. Do not create or modify GitHub Actions YAML, run deployment or claim remote CI results.
5. In standalone mode, report actual outcomes, evidence and unmet criteria to the user. If failure needs implementation changes, report concrete findings. If criteria or specification are defective, ask the user before changing them. Do not update workflow stages or create feature-workflow artifacts.
6. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 6 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and branch match `workflow.md`. Confirm `Current stage` is `evaluation`; if not, stop and follow the workflow protocol.
2. If the stage was `pending`, set it to `in_progress` and update `workflow.md`.
3. Record results in `.engineering/changes/<feature-id>/results.md` and update `workflow.md` evidence links and summary after meaningful progress and before ending a session.
4. When every approved criterion is satisfied:
   - Set the evaluation stage status to `completed`.
   - Set `pr-handoff` (optional) to `pending` and `Current stage` to `pr-handoff`.
   - Update `workflow.md` with evidence, handoff summary and next action: ask the user whether to prepare PR handoff or skip it.
   - Stop. Do not load or begin the PR handoff stage.
5. When unmet criteria exist:
   - Record the concrete unmet criterion, evidence and likely cause in `results.md`.
   - If the cause is an implementation defect, set evaluation to `failed`, reopen `implementation` as `in_progress`, set `Current stage` to `implementation` and stop with findings for the implementation stage.
   - If the cause is a defective evaluation criterion or specification, do not change criteria silently. Explain the issue, set the stage to `blocked` and ask the user whether to revise `evals.md` or `spec.md` through their owning stages and explicit re-approval. Record any approved revision and re-run affected scenarios.
   - Only if the user makes an explicit, documented decision to accept listed exceptions: record the exact decision in results and the approval ledger, mark evaluation `completed` with the exceptions clearly noted, then advance to optional `pr-handoff` and stop.
6. If a scenario cannot run, record it as blocked and explain what is needed; do not mark it passed.

## Completion checks

- Every agreed or approved scenario has an actual outcome recorded.
- Unmet criteria and any exception decision are explicit and traceable.
- No approved criterion was changed silently.
- In standalone mode, results and findings are reported to the user and no workflow state was changed.
- In feature-workflow mode, either evaluation is complete and PR handoff is next, or implementation/spec revision is correctly routed.

## Failure handling

- If a scenario cannot run, record it as blocked and explain what is needed; do not mark it passed.
- In feature-workflow mode, if branch or repository verification fails, stop and resolve the discrepancy before proceeding.
- If evidence contradicts an approval or result, record the discrepancy and stop for user decision.
- In standalone mode, do not silently rewrite criteria or specification to make a scenario pass; ask the user to approve any change and re-run it.
