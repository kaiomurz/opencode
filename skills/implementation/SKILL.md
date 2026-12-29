---
name: implementation
description: Execute an approved plan or requested change incrementally within scope, maintaining task progress, tests and evidence, either standalone or as stage 4 of the feature workflow.
---

# Implementation

Use this skill when the user wants code changes implemented. It works standalone in any workflow or as stage 4 (`implementation`) of the feature workflow.

## Inputs

Standalone inputs:

- The requested change and any approved specification, plan or evaluation criteria
- Relevant code, tests and project conventions
- Existing results or task notes when continuing work
- The global template `~/.config/opencode/feature-workflow-templates/results.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- Approved `.engineering/changes/<feature-id>/spec.md`
- Approved `.engineering/changes/<feature-id>/plan.md`
- Approved `.engineering/changes/<feature-id>/evals.md`
- Existing `.engineering/changes/<feature-id>/results.md` when task-level check results already exist

Do not load unrelated skill bodies or past conversation transcripts.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `implementation` as the current stage. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. In standalone mode, before editing code: explain your understanding of the issue in your own words; ask ambiguities one at a time and present recommendations as numbered choices; once there is a shared understanding, present a plan for explicit approval; then ask for permission and wait before modifying code. Silence is not permission. In feature-workflow mode, approved `plan.md` and `evals.md` plus the user deliberately invoking `/feature-resume` at the implementation stage count as permission; do not request an additional go-ahead prompt.
3. Execute approved tasks incrementally in dependency order. Keep changes limited to the agreed scope and plan tasks. Preserve existing style and avoid unrequested refactors, features or dependencies.
4. In standalone mode, agree unclear scope before editing; if a plan exists, maintain its task status (`pending`, `in_progress`, `completed`, `failed`, `blocked`) and record changes. Do not update workflow stages or create feature-workflow artifacts unless the user asks.
5. After each meaningful task step, update task progress and record changes/evidence. In feature-workflow mode, update `plan.md` task status and notes, and update `workflow.md` with current task, next action and any blocker.
6. Write or update tests as appropriate for the task and run the task-level verification from the plan or agreed scope. Record actual commands and outcomes; create or update a results document if the user wants one or if results already exist. Do not invent results.
7. Update affected documentation or tests only when required by the approved plan or agreed scope.
8. Do not silently change approved scope, requirements or evaluation criteria. If a plan or specification change is needed, stop and explain why; in feature-workflow mode, route the change through the owning stage and approval protocol before continuing. In feature-workflow mode, record the stage as `blocked` if the decision is pending.
9. Do not commit, push, open a PR or merge automatically. Do not run CI/CD or deploy and do not modify `.github/workflows/` YAML as part of implementation.

## Feature workflow integration

When operating as stage 4 of the feature workflow:

1. Before modifying any code, verify through the `feature-workflow` protocol that the target repository path and current Git branch match `workflow.md`. If they differ, or the branch is missing or detached, stop and resolve the discrepancy with the user. Never create a second branch because a session is new.
2. Confirm `Current stage` is `implementation`, the implementation stage is not blocked, and `spec.md`, `plan.md` and `evals.md` have recorded approvals. If prerequisites are missing, stop and follow the workflow protocol.
3. Read `workflow.md` for the current task and handoff. If the stage was `pending`, set it to `in_progress`.
4. Record task-progress changes in `.engineering/changes/<feature-id>/plan.md` and task-level check outcomes in `.engineering/changes/<feature-id>/results.md` when results exist. Update `workflow.md` after meaningful progress and before ending a session.
5. When all planned tasks are complete and their changes and evidence are recorded:
   - Set the implementation stage status to `completed`.
   - Set `verification` to `pending` and `Current stage` to `verification`.
   - Update `workflow.md` with evidence links, handoff summary and next action for a fresh session.
   - Stop. Do not load or begin the verification stage in this session.

## Completion checks

- All planned or agreed tasks are complete or explicitly documented; no approved scope was omitted silently.
- Tests and task-level verification results are recorded with actual outcomes.
- No approved artifact was changed silently.
- In standalone mode, the issue was explained, ambiguities clarified, the plan approved, explicit permission obtained before editing, the user's requested scope is implemented, and no workflow state was changed.
- In feature-workflow mode, repository and branch still match `workflow.md`, and the next stage has not been started.

## Failure handling

- If a task fails or is blocked, record the exact issue, set the task or stage to `failed` or `blocked` as appropriate, and explain what is needed. Do not mark the work complete.
- If tests fail, fix within the agreed task scope where appropriate. If fixing requires scope or plan changes, stop and request approval instead.
- In feature-workflow mode, if repository or branch verification fails, stop immediately before modifying code and resolve with the user.
- If the plan is found incorrect, stop and preserve current work. In feature-workflow mode, request a plan revision through `implementation-planning` with approval invalidation; in standalone mode, ask the user to revise the plan before continuing.
