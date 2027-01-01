---
name: feature-workflow
description: Protocol for document-driven feature workflows, including feature initialisation, branch safeguards, stage/gate state, recovery, session handoff, optional PR handoff and confirmed artifact closeout.
---

# Feature Workflow

This skill owns the feature workflow protocol. It is a set of instructions, not a running process. It does not create or spawn OpenCode sessions. The user starts each fresh session deliberately with `/feature-resume <feature-id>`. The worker skills can also be used standalone in other workflows; when they are used with this protocol, they follow their Feature workflow integration sections.

The project-local control document `.engineering/changes/<feature-id>/workflow.md` is the durable source of truth. Feature state belongs in the target project repository, not under the global OpenCode configuration directory. Place the concrete resume command `/feature-resume <feature-id>` at the very top of every `workflow.md`, filled with the actual feature ID and never the template placeholder.

## Interaction and permission discipline

This discipline applies to interactive work in the feature workflow and to standalone use of its worker skills:

- Explain your understanding of the issue or request in your own words before proposing a solution or asking detailed questions.
- Ask clarifying questions one at a time. Present your recommendations as numbered choices. Do not make assumptions when an inconsistency or ambiguity can be clarified with the user.
- Once you have a shared understanding, present a plan for explicit approval. Do not treat silence, file creation or an agent assertion as approval.
- Begin implementation or code modification only after permission. In feature-workflow mode, approved `plan.md` and `evals.md` plus the user deliberately invoking `/feature-resume` at the implementation stage count as permission; do not demand an additional go-ahead prompt. In standalone use of the `implementation` skill, ask for explicit permission and wait before editing code.

## Locations and templates

Global templates live at `~/.config/opencode/feature-workflow-templates/`:

- `workflow.md`
- `spec.md`
- `plan.md`
- `evals.md`
- `results.md`
- `handoff.md`

Per-feature files live in the target project:

```text
<project>/.engineering/changes/<feature-id>/
├── workflow.md
├── spec.md      # created during requirements
├── plan.md      # created during implementation-planning
├── evals.md     # created during evaluation-design
├── results.md   # created when verification or evaluation evidence exists
└── handoff.md   # optional, created during pr-handoff
```

Templates show structure and placeholders. Never copy placeholder text into a real feature. Record `not yet recorded` or `none` when a value is not known. Do not create artifacts before their stage produces content that belongs in them.

When the target repository contains `.engineering/project/workflow.md`, a project workflow owns the approved project documents under `.engineering/project/`. Read them as described in the Project ticket awareness section, and never write project state into the global OpenCode configuration directory.

## Stage and status vocabulary

Use these exact stage keys and order:

| Order | Stage key | Skill | Expected artifact | Terminal success |
| --- | --- | --- | --- | --- |
| 1 | `requirements` | `requirements` | `spec.md` | `approved` |
| 2 | `implementation-planning` | `implementation-planning` | `plan.md` | `approved` |
| 3 | `evaluation-design` | `evaluation-design` | `evals.md` | `approved` |
| 4 | `implementation` | `implementation` | updates `plan.md`; evidence in `results.md` when results exist | `completed` |
| 5 | `verification` | `verification` | `results.md` | `completed` |
| 6 | `evaluation` | `evaluation` | `results.md` | `completed` |
| 7 | `pr-handoff` | `pr-handoff` | `handoff.md` or documented skip | `completed` |

The seventh stage is optional. The workflow ends after local evaluation, with PR handoff available as an optional final stage. After stage 7 is completed or explicitly skipped, the workflow offers a separate confirmed closeout to remove the per-feature artifacts. Closeout is not an eighth stage and does not change the stage checklist or status vocabulary.

Use only these stage statuses: `pending`, `in_progress`, `awaiting_approval`, `approved`, `completed`, `failed`, `blocked`.

Status rules:

- `pending`: the stage has not started.
- `in_progress`: work is underway or being revised.
- `awaiting_approval`: the stage output is ready and explicitly waiting for a human approval gate.
- `approved`: an approval-gated stage (1–3) has received explicit human approval and is complete. Only use this after recording the explicit decision in the approval ledger.
- `completed`: a non-approval stage satisfied its completion gate, or the optional stage was explicitly skipped.
- `failed`: an attempted gate did not pass; record concrete findings and the rework route.
- `blocked`: progress waits on a user decision, missing access, environment problem or unresolved dependency. Record what unblocks it.

`approved` is the successful terminal status for stages 1–3. `completed` is the successful terminal status for stages 4–7. A stage must never be marked `approved` or `completed` without checking its gate.

Maintain exactly one authoritative `Current stage` in `workflow.md`. Keep the checklist statuses and the per-stage status lines identical. After meaningful progress and before ending any session, update `workflow.md` with the current task, next concrete action, blockers and handoff summary.

## Git initialisation and safeguards

Branch management happens during feature initialisation, before requirements development. It is not a stage and does not change the stage order.

Before creating or resuming feature state:

1. Determine the target project root from the current working directory. Prefer the Git top-level directory when the project is a Git repository; otherwise use the working directory.
2. Compare the target root with the global OpenCode configuration directory (`~/.config/opencode`, or `$XDG_CONFIG_HOME/opencode` when set). If they are the same, explain that feature instances belong in the target project, not the configuration repository, and stop. Proceed only if the user explicitly confirms this repository is the intended project.
3. Inspect `git status --short --branch`, the current branch and whether Git is initialised.
4. For a new feature, derive a safe feature ID and check whether `feature/<feature-id>` already exists.
5. If the repository is clean and the user is on the agreed base branch (typically `main`, but never assume it), create the branch with `git switch -c feature/<feature-id>`.
6. If the repository is already on the recorded feature branch for this feature, continue without creating another branch.
7. If uncommitted changes exist, another feature branch is checked out, or the desired branch already exists, pause and ask the user before switching, creating or reusing any branch.
8. Never automatically stash, reset, discard, force checkout, overwrite work, commit, push, open a PR or merge.
9. If the project is not a Git repository, explain the limitation. Continue only with a documented no-Git workflow after explicit user agreement; otherwise stop.
10. Record the repository path, repository identity (for example the `origin` remote URL when present, otherwise `local-only` or `none`), base branch, feature branch and branch-creation decision in `workflow.md`.

On resume, verify the target project path and the recorded branch before making changes. Do not create a second branch just because the session is new. If the path or branch differs, or the tree is detached, stop and resolve the discrepancy with the user before changing files or running modifying commands. If a user agrees to switch to the recorded branch, confirm the working tree is clean first.

The implementation skill must also verify the repository and branch match `workflow.md` before modifying code. If they differ, stop and resolve the discrepancy with the user.

## Feature ID and matching rules

Derive a safe feature ID from the new feature description:

1. Lowercase the description and replace every run of characters outside `a-z0-9` with a hyphen.
2. Split on hyphens, trim empty tokens, and drop a leading imperative verb when tokens remain (`add`, `implement`, `create`, `build`, `support`, `introduce`, `enable`, `allow`, `fix`, `update`, `improve`, `refactor`, `remove`, `delete`, `migrate`, `document`, `test`, `investigate`).
3. Drop leading articles `a`, `an`, `the` from the remaining tokens.
4. Join the first five significant tokens with hyphens. If the joined ID is longer than 48 characters, drop trailing tokens until it fits. If no tokens remain, use `feature`.
5. Validate against `^[a-z0-9]+(-[a-z0-9]+)*$`. The feature ID is also the directory name. For example, `add a csv parser` becomes `csv-parser` and normally uses branch `feature/csv-parser`.

For `/feature <arguments>`, list existing features by reading `.engineering/changes/*/workflow.md`. Match the argument against each feature's ID, its slugified form, and its original description:

- First collect exact matches: case-insensitive exact feature ID, slugified argument equal to the feature ID, or normalized original description equal to the normalized argument.
- If there are no exact matches, collect unique case-insensitive substring matches against feature IDs and original descriptions. Treat this as a match only when exactly one feature matches.
- If exactly one feature matches and the user's argument unambiguously identifies it, use the Resume feature procedure.
- If more than one feature matches, list each feature ID, description, current stage and status, then ask which feature is meant. Do not create a duplicate.
- If no feature matches, create a new feature. If the derived feature ID or directory already exists for a different description, append `-2`, `-3`, and so on until unique. If the desired `feature/<id>` branch exists for an unrelated reason, pause and ask before reusing or choosing another branch.

For `/feature-resume <arguments>`, resolve an existing feature only by ID (case-insensitive exact match). If the argument is missing, unknown or ambiguous, list existing feature IDs with short descriptions and stop. Never create a new feature from the resume command.

## Project ticket awareness

This section applies only when the target repository contains `.engineering/project/workflow.md`. Apply it together with the rules above. When no project workflow exists, the workflow stays standalone and none of these steps are required.

1. Read `.engineering/project/workflow.md` and the approved project documents it names: `brief.md`, `product.md`, `architecture.md`, `roadmap.md`, and `backlog.md` when tracking is local.
2. Resolve the ticket reference supplied with `/feature`:
   - A GitHub reference such as `#14` resolves through GitHub Issues.
   - A local reference such as `local T01` resolves to a ticket in `.engineering/project/backlog.md`.
   - When no reference is supplied, use the selected ticket recorded in the project control document.
   - If the reference cannot be resolved, report it and stop. Never guess a ticket.
3. Record the resolved ticket reference in the feature control document. Add a `Ticket reference:` line to its control metadata when the template does not carry one.
4. Accept an optional explicit short feature ID. Use it in place of the derived ID, and keep the directory, the branch and the control document consistent. When it is absent, derive the ID by the rules above.
5. Never change an approved project decision silently. If the ticket or the implementation conflicts with an approved project document, raise the conflict for discussion in the project workflow before changing any project scope or record.
6. Post the delivery evidence back to the ticket during the PR handoff, and never close the ticket. Closing stays with the project workflow.

## New feature initialisation

Follow this procedure for `/feature` when no existing feature matches:

1. Check the target project and global configuration safeguard from the Git section.
2. Perform branch inspection and the required branch decision. Establish the base branch with the user or from an unambiguous repository default; never assume `main`. Pause for user confirmation wherever the Git safeguards require it, including when the current branch is not the agreed base branch. Record the decision; do not guess the base branch.
3. Derive the feature ID and create `.engineering/changes/<feature-id>/workflow.md` from `feature-workflow-templates/workflow.md`.
4. Fill in the concrete resume command at the top as `/feature-resume <feature-id>`, plus the metadata, repository and branch fields, the stage checklist and stage details. Set the `requirements` stage to `in_progress`, all later stages to `pending`, `Current stage` to `requirements`, and `Overall status` to `in_progress`. Keep next action pointing to requirements work.
5. Load the `requirements` skill and begin the requirements stage. Do not load or begin later stage skills.

When `.engineering/project/workflow.md` exists in the target repository, also resolve the ticket reference and record it in the feature control document during step 4, following the Project ticket awareness section.

If the argument unambiguously identifies an existing feature, run the Resume feature procedure instead. If ambiguous, ask which feature is meant and do not create a duplicate.

## Resume feature procedure

1. Resolve the feature in the current project's `.engineering/changes/<feature-id>/`. If it cannot be found or is ambiguous, list existing features or state the unknown ID and stop. Do not create a new feature.
2. Read `workflow.md` and verify the recorded target project path matches the current project. Then verify the current Git branch matches the recorded feature branch, or that the recorded no-Git decision still matches the repository state. If the path, branch or Git state differs, stop and resolve the discrepancy with the user before making changes.
3. Read the control document and only the artifacts needed for the current stage. Do not load every skill body or rely on past conversation transcripts.
4. Check for inconsistent state:
   - If `Current stage` disagrees with the checklist/stage details, or a stage is terminal without a recorded gate decision, stop and report the inconsistency. Reconstruct state from `workflow.md` and artifacts only when the evidence is clear; never invent approval.
   - If all seven stages are terminal (`approved` or `completed`) and `Overall status` is `completed`, do not reopen or advance a stage. Offer the post-workflow closeout confirmation described below, then stop or perform only the explicitly confirmed teardown.
   - If the current stage is already `approved` or `completed`, the gate is validly recorded, and an unfinished stage remains, advance `Current stage` to the next unfinished stage and set that stage to `pending` if it is still `pending`, then stop and give a fresh-session handoff. Do not perform another stage in the same session.
   - If the current stage is `failed`, make sure the workflow's next action and rework stage are consistent; set the rework stage to `in_progress` and follow that stage.
   - If the current stage is `awaiting_approval`, load that stage's skill only to present the pending approval or process the user's explicit decision.
   - If the current stage is `blocked`, explain the blocker and ask what is needed to unblock; do not clear it by assumption.
5. Load only the current stage skill and read its required inputs. Set the stage to `in_progress` if it is `pending` and you are starting it. Continue that stage, updating `workflow.md` after meaningful progress.
6. Do not perform more than one stage per session by default. When the current stage reaches its gate, record the actual outcome, update the workflow to point to the next stage, provide a short handoff and stop. The user starts the next session with `/feature-resume <feature-id>`.

If context grows too large mid-stage, update the workflow with current task, progress, next action and blockers, then invite the user to start a fresh session for the same stage without losing progress.

## Stage gates and transitions

- Requirements: produce `spec.md` with stable requirement IDs, scope, constraints, non-functional requirements, acceptance criteria, exclusions and open questions. Gate: explicit human approval. Set `approved` only after the user explicitly approves the content.
- Implementation planning: produce `plan.md` from the approved spec with task IDs, dependencies, risks, affected modules and per-task verification. Gate: explicit human approval. Set `approved` only after explicit approval.
- Evaluation design: produce `evals.md` with measurable positive, negative and boundary scenarios mapped to requirement IDs and a chosen automated test, manual check or metric for each. Gate: explicit human approval. Do not change approved criteria silently after implementation starts.
- Implementation: execute approved tasks incrementally, maintain task-level progress in `plan.md`, write or update tests as appropriate, and record changes and task evidence. Gate: planned tasks complete and evidence recorded. Set `completed` only when that evidence exists. Do not silently change approved scope.
- Verification: run applicable local unit, integration, regression and static/build checks and record exact commands and actual outcomes in `results.md` and `workflow.md`. Gate: required checks pass. On failure, record concrete findings, set verification to `failed`, reopen implementation as `in_progress`, make it the current stage and stop; do not fix code inside verification.
- Evaluation: execute the acceptance evaluations already defined in `evals.md`, record actual evidence and unmet criteria in `results.md`. Gate: criteria satisfied, or an explicit documented human decision accepts listed exceptions. On failure, return to implementation with concrete findings or route a specification revision through explicit approval. Never present a failed criterion as passed.
- PR handoff (optional): review the final diff for unintended changes, summarise implementation and verification/evaluation evidence, list known limitations and prepare a PR description. Gate: `handoff.md` complete or the stage explicitly skipped by the user. Do not create or push a PR without explicit user authorisation, and never automatically commit, push, open a PR or merge. Do not run CI/CD or deploy, and do not create or modify `.github/workflows/` YAML files; those belong to project-specific CI/CD outside this workflow. Once the stage is `completed` or explicitly skipped, offer the confirmed closeout described below.

When a gate is reached, ask the user clearly and record the actual response. Silence, file creation or an agent assertion is not approval.

On successful completion of a stage:

1. Update the stage status to `approved` or `completed` as appropriate and, when applicable, append the explicit decision, evidence note and date only if known to the approval ledger.
2. Set the next stage in order to `pending` (or start the rework route on failure) and update `Current stage` to that next stage. Do not begin it.
3. Update next action, blockers, decision log and handoff summary.
4. Give a concise handoff and stop. The next fresh session uses `/feature-resume <feature-id>`.

## Post-workflow closeout

Closeout removes the project-local workflow artifacts only after the whole feature workflow is finished. It is not a stage and must not run earlier: verification, evaluation and PR handoff still need the artifacts.

Trigger closeout only when stage 7 (`pr-handoff`) is `completed` (including an explicit skip) and `Overall status` is `completed`, or when `/feature-resume <feature-id>` finds a fully completed workflow whose per-feature directory still exists.

Closeout procedure:

1. Ask the user for explicit confirmation to remove `.engineering/changes/<feature-id>/` and its contents (`workflow.md`, and any `spec.md`, `plan.md`, `evals.md`, `results.md` and `handoff.md`). State that Git branches, commits and PRs will not be deleted. Default is retention: silence, an unrelated answer or no explicit yes means do not delete anything.
2. If the user declines or does not explicitly confirm, retain all files. Record "closeout declined; artifacts retained" in the decision log and handoff summary, and stop. A later `/feature-resume <feature-id>` for the completed workflow may offer closeout again.
3. On explicit confirmation, verify the current project root matches `workflow.md`, confirm the feature ID matches `^[a-z0-9]+(-[a-z0-9]+)*$`, and resolve the target as `.engineering/changes/<feature-id>` within that project. Delete only that feature directory and its contents. Remove `.engineering/changes/` only if it is empty after the feature directory is removed.
4. Never delete Git branches, commits, PRs, `.git`, any parent project files or anything outside the feature directory. Do not commit, push or run CI/CD as part of closeout.
5. Verify the target directory is gone and report which artifact directory was removed. If deletion fails, report the actual failure and remaining files; do not claim success.

After a successful closeout, `workflow.md` no longer exists, so report completion and stop. The user may recover prior artifacts from version control if they were committed.

## Artifact changes and approval invalidation

Do not silently change an approved artifact. If the user requests a change, or work uncovers a need for one:

- Before approval, revise the artifact in its stage with status `in_progress`, then present it for approval again.
- After approval, reopen the owning stage as `in_progress`, make the change, present it for explicit approval again and append a decision-log entry.
- If the approved `spec.md` changes, mark dependent planning and evaluation-design approvals as invalid: reset their statuses to `pending` (or `blocked` if waiting on revision) and record why. Revisit the plan and evals through their gates before further implementation.
- If the approved `plan.md` changes, revisit evaluation-design if criteria or tasks are affected and mark any dependent completed work as needing rework. Do not erase verification/evaluation evidence; supersede it clearly in `results.md`.
- If approved evaluation criteria in `evals.md` change, require explicit human approval of the revision and record the reason. After implementation has started, never change criteria silently; affected results must be re-run.
- Keep earlier approval ledger entries as history; add new entries for new decisions instead of rewriting history.

## Evidence and honesty

Record commands actually run and their actual outcomes in `results.md`, with the workflow linking to that evidence. Report unavailable, skipped or blocked checks as such. Local checks are not remote CI: never claim GitHub Actions or deployment passed based on local results. Do not run CI/CD or deploy as part of this workflow.

## Session handoff format

Keep the handoff in `workflow.md` concise: feature ID, current stage and status, completed gates, current task, next concrete action, blockers, artifact links and anything the next session must not assume. Update it before ending a session. The next session is always user-started; stage selection is document-driven.
