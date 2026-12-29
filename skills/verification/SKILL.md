---
name: verification
description: Run applicable local checks, record exact commands and actual outcomes, and report concrete failures for rework, either standalone or as stage 5 of the feature workflow.
---

# Verification

Use this skill when the user needs local checks run and their outcomes recorded. It works standalone in any workflow or as stage 5 (`verification`) of the feature workflow.

## Inputs

Standalone inputs:

- The change, task, specification or checks to verify
- Project test, lint, type-check, build and script configuration
- Any existing plan or acceptance criteria
- Existing results documentation when adding outcomes
- The global template `~/.config/opencode/feature-workflow-templates/results.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- Approved `.engineering/changes/<feature-id>/plan.md` (verification plan and per-task checks)
- `.engineering/changes/<feature-id>/spec.md` and `evals.md` as needed for expected behaviour
- Existing `.engineering/changes/<feature-id>/results.md`

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `verification` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Identify the required local checks from the plan, the user's request, applicable project scripts/config and relevant regression checks: unit, integration, regression, static analysis, type checks and build checks as applicable. Do not create or modify GitHub Actions YAML and do not run CI/CD or deployment.
3. Run the applicable checks locally. Record for each check the exact command, environment, repository/branch/revision, actual outcome and key output in results documentation. Create a results document from the template when first recording results in feature-workflow mode, or where the user asks in standalone mode.
4. Do not edit application code as part of verification; report findings so implementation can fix them. Do not silently skip required checks. If a check cannot run because tooling or access is missing, record it as blocked or not run and explain.
5. In standalone mode, report the actual outcomes and concrete findings to the user. Do not update workflow stages or create feature-workflow artifacts.
6. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 5 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and branch match `workflow.md`. Confirm `Current stage` is `verification`; if not, stop and follow the workflow protocol.
2. If the stage was `pending`, set it to `in_progress` and update `workflow.md`.
3. Write outcomes to `.engineering/changes/<feature-id>/results.md`. Update `workflow.md` evidence links and command/outcome summary. Keep checklist and stage detail statuses consistent.
4. If all required checks pass:
   - Set the verification stage status to `completed`.
   - Set `evaluation` to `pending` and `Current stage` to `evaluation`.
   - Update `workflow.md` with evidence summary and handoff for a fresh session.
   - Stop. Do not load or begin the evaluation stage.
5. If any required check fails:
   - Record concrete findings in `results.md`: exact command, exit status, key errors, reproduction and affected task/requirement where clear.
   - Set the verification stage status to `failed`.
   - Reopen `implementation` as `in_progress`, set `Current stage` to `implementation`, update the affected task status in `plan.md` to `in_progress` or `blocked`, and set workflow next action to fix the listed findings.
   - Update handoff and stop. Do not fix code inside the verification stage and do not mark verification complete.
6. If a required check cannot run, record why, set the stage to `blocked`, and ask the user how to resolve the environment or tooling gap.

## Completion checks

- Required checks and their exact outcomes are recorded.
- No pass is claimed without an actual run.
- Local results are not reported as remote CI or deployment success.
- In standalone mode, findings are reported to the user and no workflow state was changed.
- In feature-workflow mode, either verification is `completed` and evaluation is next, or verification is `failed`/`blocked` with findings and routing recorded.

## Failure handling

- If a required check cannot run, do not mark it passed. Record why and ask the user how to resolve the environment or tooling gap.
- If there are no configured checks for a required verification area, report that gap to the user and record the limitation; do not invent a passing check.
- In feature-workflow mode, if branch or repository verification fails, stop and report the discrepancy before running modifying commands.
- If evidence or outcomes contradict a prior result, record the discrepancy and stop for user decision.
