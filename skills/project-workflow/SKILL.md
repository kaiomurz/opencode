---
name: project-workflow
description: Own the project-level initialise, resume and modify procedures: what to build, why it matters, in what order to deliver it, and whether the integrated result achieves the intended outcome. Use it for a project that needs its defining stages (project-discovery, product-definition, technical-direction, project-roadmap, backlog-management), its delivery-cycle stages (ticket-selection, feature-delivery, integration-evaluation, project-reassessment, milestone-review), or when `/project`, `/project-resume` or `/project-modify` is invoked.
---

# Project Workflow

This skill owns the project workflow protocol. It is a set of instructions, not a running process. It does not create or spawn OpenCode sessions. The user starts each fresh session deliberately with `/project-resume <project-id>`.

The project-local control document `.engineering/project/workflow.md` is the durable source of truth. It lives in the target project repository, never in the global OpenCode configuration directory. Place the concrete resume command `/project-resume <project-id>` at the very top of every `workflow.md`, filled with the actual project ID and never the template placeholder.

The project workflow decides what to build, why it matters and in what order to deliver it. It does not implement features. Feature delivery stays with `/feature`, which keeps its own approval gates.

## Relationship to the feature workflow

- `/feature` delivers one selected ticket. The project workflow selects it, then checks whether the integrated product achieves the intended outcome.
- This skill is the project-level counterpart of `feature-workflow`: same shape, same stage and status vocabulary, same session rules and same evidence discipline.
- The change to the feature workflow is limited to the handoff: it detects an existing project workflow, resolves a ticket reference, records the ticket in its control document and posts evidence back. It never changes an approved project decision silently.
- The project has no `completed` or `archived` state, no completion approval gate and no closeout procedure. A milestone can be complete while the project continues.

## Locations and templates

Global templates live at `~/.config/opencode/project-workflow-templates/`:

- `workflow.md`
- `brief.md`
- `product.md`
- `architecture.md`
- `roadmap.md`
- `ideas.md`
- `backlog.md`
- `evaluation.md`

Project artifacts live in the target project:

```text
<project>/.engineering/project/
├── workflow.md        # always
├── brief.md           # project-discovery
├── product.md         # product-definition
├── architecture.md    # technical-direction; also holds the significant decisions and their rationale
├── roadmap.md         # project-roadmap; owns milestone intent
├── ideas.md           # recorded ideas
├── backlog.md         # only while tracking locally
├── decisions/         # available location, used only when a stage has content for it
└── evaluations/       # <milestone>.md, created when evidence exists
```

Templates show structure and placeholders. Never copy placeholder text into a real project. Record `not yet recorded` or `none` when a value is not known. Create an artifact only when the producing stage has content for it. Decisions and their rationale are recorded in the control document's decision log; significant technical decisions are held in `architecture.md`.

The agent writes only inside the target project. It never writes project state into the global configuration directory.

## Stage and status vocabulary

Use these exact stage keys, in this order:

| Order | Stage key | Skill | Expected artifact | Gate |
| --- | --- | --- | --- | --- |
| 1 | `project-discovery` | `project-discovery` | `brief.md` | approval |
| 2 | `product-definition` | `product-definition` | `product.md` | approval |
| 3 | `technical-direction` | `technical-direction` | `architecture.md` | approval |
| 4 | `project-roadmap` | `project-roadmap` | `roadmap.md` | approval |
| 5 | `backlog-management` | `backlog-management` | `backlog.md`, or approved remote tickets | approval |
| 6 | `ticket-selection` | `ticket-selection` | the selected ticket | approval |
| 7 | `feature-delivery` | the existing `/feature` workflow | the feature control document and its evidence | evidence |
| 8 | `integration-evaluation` | `integration-evaluation` | `evaluations/<milestone>.md` | evidence |
| 9 | `project-reassessment` | `project-reassessment` | amendments to the project documents | approval |
| 10 | `milestone-review` | `milestone-review` | the milestone outcome in `evaluations/<milestone>.md` | evidence, then approval of milestone completion |

Initialisation shares one session with `project-discovery` and is not a separate stage.

Use only these stage statuses: `pending`, `in_progress`, `awaiting_approval`, `approved`, `completed`, `failed`, `blocked`.

Status rules:

- `pending`: the stage has not started.
- `in_progress`: work is underway or being revised.
- `awaiting_approval`: the stage output is ready and explicitly waiting for an approval gate.
- `approved`: an approval-gated stage has received explicit human approval and is complete. Use it only after recording the explicit decision in the approval ledger.
- `completed`: an evidence-gated stage satisfied its gate.
- `failed`: an attempted gate did not pass; record concrete findings and the rework route.
- `blocked`: progress waits on a user decision, missing access, an environment problem or an unresolved dependency. Record what unblocks it.

For approval-gated stages, `approved` is the successful terminal status. For evidence-gated stages, `completed` is the successful terminal status. A stage must never reach a terminal status without its gate being satisfied.

Maintain exactly one authoritative `Current stage` in `workflow.md`. Keep the checklist statuses and the per-stage status lines identical. After meaningful progress and before ending any session, update `workflow.md` with the current task, next action, blockers and handoff summary.

## The gate table is authoritative

Two gate types apply. This table is the single authority; stage skills do not restate it.

- Decisions are gated on explicit human approval. The stages that produce a decision are `project-discovery`, `product-definition`, `technical-direction`, `project-roadmap`, `backlog-management`, `ticket-selection` and `project-reassessment`, plus milestone completion.
- Objectively verifiable outcomes are gated on evidence: `feature-delivery` on completed implementation with verification and evaluation evidence, and `integration-evaluation` on a demonstrated outcome, or an explicit documented human decision that accepts listed exceptions.

Silence, file creation, an existing document or an agent assertion is never approval. Record the actual explicit response in the approval ledger.

## Session rules

- A session advances at most one stage. A stage may span several sessions.
- Load only this protocol skill, the current stage skill and the artifacts the current stage needs.
- Before a session ends, update `workflow.md` with the current task, the next concrete action, blockers and a handoff summary. A fresh session must be able to resume from `workflow.md` alone.
- Never infer approval, and never mark a stage terminal without its gate.

## Initialise a project

Follow this procedure for `/project` when no existing project workflow is found.

1. Confirm the project root and inspect existing tooling, code, documentation, Git state and remotes. Check for an existing `.engineering/project/workflow.md` and offer to resume it instead of initialising.
2. Never create or rename the project directory and never run application scaffolding tools. The user creates the directory and selects the initial tooling.
3. Assume a Git repository. If Git is absent, prompt the user and stop rather than continue silently.
4. Confirm the base branch by inspection and never assume a name. Create a short-lived documentation branch, `docs/project-definition` by default, only with authorisation and only when the working tree is clean. Pause and ask before switching, creating or reusing any branch. Never stash, reset, discard or force checkout.
5. Ask how work is tracked: GitHub, local, or decide later. Record the answer in the control document.
6. Obtain permission before creating workflow artifacts, then derive the project ID and create `.engineering/project/workflow.md` from `project-workflow-templates/workflow.md`. Fill the concrete resume command at the top as `/project-resume <project-id>`, and record the identity, tracking choice, base language, lifecycle state, current stage and status.
7. Do not create later artifacts early. Each artifact is created only when its producing stage has content.
8. Continue directly into `project-discovery` in the same session.

Derive a safe project ID from the project name or request:

1. Lowercase the text and replace every run of characters outside `a-z0-9` with a hyphen.
2. Split on hyphens, trim empty tokens, and drop a leading imperative verb when tokens remain (`add`, `implement`, `create`, `build`, `support`, `introduce`, `enable`, `allow`, `fix`, `update`, `improve`, `refactor`, `remove`, `delete`, `migrate`, `document`, `test`, `investigate`).
3. Drop leading articles `a`, `an`, `the` from the remaining tokens.
4. Join the first five significant tokens with hyphens. Drop trailing tokens until the ID fits 48 characters.
5. Validate against `^[a-z0-9]+(-[a-z0-9]+)*$`. If no tokens remain, use `project`.

## Resume a project

Follow this procedure for `/project-resume <project-id>`.

1. Resolve the project from the current project's `.engineering/project/workflow.md`. If it is missing or the ID does not match, say so and stop. Never initialise a project from the resume path.
2. Read `workflow.md` and verify the recorded repository path matches the current project. Then verify the current Git branch matches the recorded documentation or feature branch, or that the recorded no-Git decision still matches. If the path, branch or Git state differs, or the tree is detached, stop and resolve the discrepancy with the user before making changes.
3. Read the control document and only the artifacts the current stage needs. Do not load every skill body or rely on past conversation transcripts.
4. Check for inconsistent state. If `Current stage` disagrees with the checklist or stage details, or a stage is terminal without a recorded gate decision, stop and report the inconsistency. Reconstruct state from `workflow.md` and artifacts only when the evidence is clear; never invent approval.
5. If the current stage is already terminal and an unfinished stage remains, advance to the next unfinished stage, record it, and hand off. Do not run two stages in one session.
6. If the current stage is `failed`, make the rework stage `in_progress` and follow it. If it is `awaiting_approval`, present the pending approval. If it is `blocked`, explain the blocker and ask what is needed to unblock.
7. Reconcile project state with feature evidence: check the available feature evidence, the ticket, the Git state, any pull request and the checks. Distinguish implemented, verified, integrated and released work. A finished feature workflow alone establishes neither merge nor release.
8. Load only the current stage skill, set the stage to `in_progress` if it is `pending`, and continue that stage.
9. When the stage reaches its gate, record the actual outcome, update `workflow.md` to point to the next stage, give a short handoff and stop.

## Modify a project

Follow this procedure for `/project-modify`.

1. Capture the requested change in your own words.
2. Assess its impact across the project documents, the tickets and the evaluations. Name the affected documents, tickets and evaluations.
3. Present that impact assessment before applying any amendment.
4. Propose the amendments, then obtain explicit human approval before applying them.
5. A scope change to an approved ticket requires fresh approval before the ticket is amended.
6. When approval is given, apply the amendments, preserve the earlier decision and its rationale, and state the effect on related documents, tickets, completed functionality and evaluations. Related changes can be grouped.
7. Approved project documents are revised continuously. There is no formal reopening of project stages and no automatic invalidation of downstream approvals, unlike the stricter feature workflow rules.

## Tracking rules

- Maintain one authoritative backlog. Use GitHub Issues and milestones when tracking is GitHub, and `backlog.md` when tracking is local.
- Changing trackers requires an explicitly approved migration. An outage never authorises a second backlog.
- Request authorisation for a remote repository at backlog time, the first point where a remote is needed, and check for existing issues before publishing approved tickets.
- Record the tracking choice in the control document, and record `decided later` until it is decided. Revisit a deferred choice before creating the backlog.

## Idea rules

- Record an idea only after discussing it and obtaining agreement. This includes suggestions from the agent.
- Each recorded idea carries its origin, status, a short rationale and any trigger for reconsideration.
- An accepted idea is promoted to the product or architecture documents and the roadmap, or, when it is small and within approved objectives, directly to the backlog. Link the original idea to the resulting records. An agreed roadmap item can return to the ideas list when its justification weakens.
- Review the relevant ideas after each ticket, before milestone planning, during an architecture revision and on request. Review all outstanding ideas at milestone boundaries.
- Discussing an idea never changes approved scope and never interrupts active delivery.

## Evaluation and milestone rules

- Record integration and milestone evidence in `.engineering/project/evaluations/<milestone>.md` and link it from the control document.
- Define evaluations progressively: product journeys during `product-definition`, milestone scenarios during `project-roadmap`, and ticket criteria during `backlog-management`.
- A milestone is never recorded complete on the strength of closed tickets alone. Demonstrate the integrated outcome, check for regressions, and record failures, blocked checks and accepted exceptions.
- The milestone completion gate folds into `project-reassessment` when the two coincide, with the milestone named explicitly. Otherwise `milestone-review` runs alone.
- Reaching the MVP triggers a review. The user can continue development, pause or enter maintenance, and can resume development later.

## Language rules

- Use plain engineering language in discussions, instructions and generated documents. Use no corporate jargon.
- Take the base language from the repository. Recommend the remaining technology only after the scope is discussed, and obtain approval for it at `technical-direction`.

## Artifact changes and approval

- Do not silently change an approved artifact. Reopen the owning stage as `in_progress`, make the change, present it for explicit approval, and record the decision.
- When an approved document changes, state the effect on related documents, tickets and evaluations. Downstream project approvals are not automatically invalidated, but the effect must be explained and recorded.
- Keep earlier approval ledger entries as history. Add new entries rather than rewriting history.
- If a change needs a different ticket scope, route it through the ticket's approval gate.

## Evidence and honesty

- Record commands actually run and their actual outcomes, with the artifact that holds the evidence.
- Report unavailable, skipped or blocked checks as such. Local checks are not remote CI; never claim a remote result from a local check.
- Never commit, push, merge or open a pull request automatically. Never run CI/CD or deploy, and never create or modify CI configuration.

## Handoff format

Keep the handoff in `workflow.md` concise:

- Project ID, current stage and status.
- Completed gates and the current task.
- The single next concrete action.
- Blockers, or none.
- Artifact links, and anything the next session must not assume.

Update it before ending a session. The next session is always user-started; stage selection is document-driven.
