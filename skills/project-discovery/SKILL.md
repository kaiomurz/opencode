---
name: project-discovery
description: Define what the project is for: the problem, users, use cases, desired outcomes, success measures, constraints, assumptions, non-goals and open questions, recorded in brief.md. Use during the project-discovery stage, which shares one session with initialisation, or when the brief must be revisited.
---

# Project Discovery

Use this skill for the `project-discovery` stage of the project workflow. Initialisation shares one session with this stage.

## Inputs

- The project request, and any existing documentation, code, tests and Git state
- The control document `.engineering/project/workflow.md` with its tracking choice and lifecycle state
- The template `project-workflow-templates/brief.md`

## Procedure

1. Confirm the project root and inspect the existing tooling, documentation, code, Git state and remotes. For an existing codebase, establish what already works before proposing changes, and respect prior tooling choices.
2. Discuss the problem, users, use cases, desired outcomes, success measures, constraints, assumptions and non-goals with the user. Challenge assumptions and recommend improvements, explaining the evidence, benefits, costs and consequences. Retaining the current approach is a valid recommendation.
3. Use plain engineering language, with no corporate jargon, and take the base language from the repository.
4. Record only agreed content in `.engineering/project/brief.md`, created from `project-workflow-templates/brief.md`. Create the file when the stage has content for it, and do not pre-declare later artifacts.
5. Set the stage to `awaiting_approval` and present the brief.
6. Do not revise an approved brief silently. Route a change through the modify procedure.

## Gate

Explicit human approval of `brief.md`. Silence, file creation or the existence of the document is not approval. Record the decision in the approval ledger of `.engineering/project/workflow.md`.

## Handoff

Update `.engineering/project/workflow.md` with the current task, the next concrete action, blockers and a handoff summary. On approval, set the stage to `approved`, advance `Current stage` to the next stage in the protocol order, and stop.
