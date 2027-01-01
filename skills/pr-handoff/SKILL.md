---
name: pr-handoff
description: Review a final diff, summarise implementation and evidence, prepare a PR description, and support optional confirmed workflow artifact closeout, either standalone or as stage 7 of the feature workflow.
---

# PR Handoff

Use this skill when the user needs a pull-request handoff. It works standalone in any workflow or as the optional stage 7 (`pr-handoff`) of the feature workflow.

## Inputs

Standalone inputs:

- Final project diff and repository status
- The specification, plan, results or user notes that describe the change
- Existing handoff or PR description when revising it
- The global template `~/.config/opencode/feature-workflow-templates/handoff.md` when useful

In feature-workflow mode, also read:

- `.engineering/changes/<feature-id>/workflow.md`
- `.engineering/changes/<feature-id>/spec.md`, `plan.md`, `evals.md` and `results.md`
- Existing `.engineering/changes/<feature-id>/handoff.md` when resuming

Do not load unrelated skill bodies, past conversation transcripts or begin CI/CD work.

## Procedure

1. Identify the mode. You are in feature-workflow mode when invoked through `/feature-resume`, or when continuing an existing feature whose `workflow.md` names `pr-handoff` as the current stage or whose completed workflow is offered closeout. Otherwise work standalone; do not require or create `workflow.md` in standalone mode.
2. Review the final diff for unintended changes. Inspect status and diff, including untracked files, and check that changes align with the agreed scope or approved specification and plan. Record what was inspected.
3. Summarise implementation, requirement coverage where applicable, verification and evaluation evidence, known limitations or risks, and any uncommitted/untracked files. Do not overstate evidence or claim CI/deployment success.
4. Prepare a clear PR title and description with evidence references and authorization status, in the user-specified handoff file or in the conversation when standalone.
5. Do not automatically commit, push, open a PR or merge. Do not create or modify `.github/workflows/` YAML files and do not run CI/CD or deploy. Do not push or create a PR unless the user explicitly authorises that action; record the exact scope of any authorization and the result. If authorization is absent, leave the PR description ready for the user.
6. Do not offer or perform feature-workflow artifact closeout in standalone mode. Closeout applies only to project-local feature-workflow artifacts in feature-workflow mode.
7. In feature-workflow mode, also follow the Feature workflow integration section below.

## Feature workflow integration

When operating as stage 7 of the feature workflow:

1. Verify through the `feature-workflow` protocol that the target repository and branch match `workflow.md`. Confirm `Current stage` is `pr-handoff`.
2. Confirm the evaluation stage is complete, or has an explicitly documented exception decision. If not, stop and follow the workflow protocol.
3. Ask the user whether to prepare PR handoff or explicitly skip the optional stage. If the user explicitly skips:
   - Set stage 7 status to `completed` and record "skipped by explicit user decision" in the workflow decision log and handoff summary.
   - Set `Overall status` to `completed`. Do not create `handoff.md`.
   - Follow the Post-workflow closeout section below before stopping.
4. If preparing handoff, set stage 7 to `in_progress` and update `workflow.md`.
5. Review the final diff, summarise implementation and evidence, and create or update `.engineering/changes/<feature-id>/handoff.md` from the template with the PR title, description, evidence references, limitations and authorization status. Keep detailed narrative in `handoff.md`, not in `workflow.md`.
6. Update `workflow.md` after meaningful progress and before ending a session.
7. When `handoff.md` is complete and the diff review found no unresolved unintended changes:
   - Set stage 7 status to `completed` and `Overall status` to `completed`.
   - Update `workflow.md` handoff summary.
   - Follow the Post-workflow closeout section below. Do not run CI/CD or deployment as a follow-up.

### Project ticket handoff

Apply this subsection when the target repository contains `.engineering/project/workflow.md` and the feature control document records a ticket reference. Skip it otherwise.

- Post the implementation evidence to the ticket: a short summary, the verification and evaluation outcomes from `results.md`, and the known limitations. For a GitHub ticket, post through GitHub Issues. For a local ticket such as `local T01`, update the ticket record in `.engineering/project/backlog.md`.
- Link the pull request on the ticket. Creating or pushing the pull request still needs explicit user authorisation.
- Do not close the ticket. Closing stays with the project workflow, and this stage states that it does not close the ticket.
- Respect the recorded tracking choice, the remote permissions and the single authoritative backlog. Never keep a second record of the ticket.

## Post-workflow closeout

This section applies only in feature-workflow mode. After stage 7 is completed in either path (handoff prepared or explicitly skipped), offer to remove the per-feature workflow artifacts:

1. Ask the user for explicit confirmation to remove `.engineering/changes/<feature-id>/` and its contents. State clearly that Git branches, commits and PRs will not be deleted and that retention is the default.
2. If the user declines, is silent or does not explicitly confirm, delete nothing. Record "closeout declined; artifacts retained" in the workflow decision log and handoff summary, then stop.
3. If the user explicitly confirms, verify the current project root matches `workflow.md`, validate that `<feature-id>` matches `^[a-z0-9]+(-[a-z0-9]+)*$`, and resolve the target as `.engineering/changes/<feature-id>` inside the current project.
4. Delete only that feature directory and its contents. Remove `.engineering/changes/` only if it is empty after the feature directory is removed.
5. Never delete Git branches, commits, PRs, `.git`, any parent project files or anything outside the feature directory. Do not commit, push, open a PR, merge or run CI/CD as part of closeout.
6. Verify the feature directory is gone and report what was removed. If deletion fails, report the actual failure and remaining files; do not claim success.

After successful deletion, `workflow.md` no longer exists, so finish with a concise report and stop. On a future `/feature-resume <feature-id>` for a completed workflow whose artifacts remain, the workflow protocol offers this same closeout confirmation.

## Completion checks

- The diff was reviewed and unintended changes are reported or resolved.
- The handoff contains summary, evidence, limitations and PR description when handoff was prepared, or the workflow skip is recorded.
- Any Git push or PR action had explicit user authorization; no automatic commit, push, PR or merge occurred.
- CI/CD and deployment were not run and no GitHub Actions YAML was modified as part of workflow setup.
- In standalone mode, no feature-workflow state or artifacts were changed and no closeout was offered.
- In feature-workflow mode, closeout was explicitly offered, and artifacts were deleted only after explicit confirmation or retained and recorded when declined.

## Failure handling

- If unintended or suspicious changes are present, stop and resolve with the user before completing handoff; in feature-workflow mode, record the issue in `workflow.md` and set the stage to `blocked` if unresolved.
- If evaluation is incomplete or evidence is missing, do not invent results; report the gap and stop or route back through the workflow protocol in feature-workflow mode.
- If an explicitly authorized Git/PR action fails, report the actual failure and do not claim success; update handoff status and blockers.
- In feature-workflow mode, if the repository or branch does not match `workflow.md`, stop and resolve the discrepancy before preparing or performing any Git action.
- If closeout deletion fails, report the actual error and remaining files, do not claim the directory was removed, and leave Git history and unrelated files untouched.
