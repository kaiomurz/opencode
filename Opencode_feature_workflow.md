# Build specification: global OpenCode feature workflow

You are operating in `~/.config/opencode/`. Implement the following system now, creating actual files. Do not merely describe a plan. Preserve existing user configuration and avoid overwriting unrelated files. If an intended file exists, inspect and merge carefully.

## Objective

Build a reusable, global, **document-driven feature-development workflow**. From any project, `/feature add a csv parser` creates a project-local control document and starts an interactive requirements stage. The user can close that session, open a **fresh** OpenCode session in the same project, and run `/feature-resume csv-parser` to continue at the next incomplete stage. No external orchestrator, automatic session spawning, or long-running parent session is required. The user deliberately controls session boundaries; the control document determines the next action. The workflow ends after local evaluation, with an optional PR handoff. CI/CD remains project-specific and outside the agentic workflow.

## Locations

Create globally:

```text
~/.config/opencode/
├── commands/
│   ├── feature.md
│   └── feature-resume.md
├── skills/
│   ├── feature-workflow/SKILL.md
│   ├── requirements/SKILL.md
│   ├── implementation-planning/SKILL.md
│   ├── evaluation-design/SKILL.md
│   ├── implementation/SKILL.md
│   ├── verification/SKILL.md
│   ├── evaluation/SKILL.md
│   └── pr-handoff/SKILL.md
└── feature-workflow-templates/
    ├── workflow.md
    ├── spec.md
    ├── plan.md
    ├── evals.md
    ├── results.md
    └── handoff.md
```

For each feature, create in the **current project repository**, not under global OpenCode configuration:

```text
<project>/.engineering/changes/<feature-id>/
├── workflow.md
├── spec.md             # created when the stage produces it
├── plan.md             # created when the stage produces it
├── evals.md            # created when the stage produces it
└── results.md          # created when results exist
```

Do not populate unfinished artifacts with misleading completed content. The global templates can contain headings/placeholders.

## Architecture

- `commands/feature.md`: thin slash-command entry point, using `$ARGUMENTS`. Interpret a new feature description, derive a safe, unique slug, safely initialise or select its Git feature branch, initialise its project-local directory and control document, and start the requirements skill. If the argument unambiguously identifies an existing feature, resume it rather than creating a duplicate. If ambiguous, list matches and ask which feature.
- `commands/feature-resume.md`: thin slash-command entry point using `$ARGUMENTS`; find an existing feature by ID, read its control document, and run the next permitted action. Never create a new feature when resuming.
- `feature-workflow/SKILL.md`: owns the workflow protocol, stage sequencing, state interpretation, artifact references, approval rules, recovery, and handoff discipline. It is **not** an external process and must not claim to spawn sessions.
- Worker skills: each describes inputs, interaction procedure, outputs, completion checks and failure handling. Load only the current stage skill and necessary project artifacts; do not indiscriminately load all skill bodies or past transcripts.
- Control document: project-local durable state and handoff instructions, **not** a running controller. It must be concise and machine-/human-readable.

## Git branch initialisation and safeguards

Branch management belongs to **feature workflow initialisation**, not the implementation skill. Before requirements development:

1. Determine the target project repository and inspect `git status --short --branch`, current branch, and whether Git is initialised.
2. Derive a safe feature branch name, normally `feature/<feature-id>`, and check whether it already exists.
3. If the repository is clean and the user is on the agreed base branch (typically `main`, but never assume it), create the feature branch with `git switch -c feature/<feature-id>`.
4. If already on the recorded feature branch, continue without creating another.
5. If uncommitted changes exist, another feature branch is checked out, or the desired branch already exists, **pause and ask** before switching, creating or reusing branches. Never automatically stash, reset, discard, force checkout, or overwrite work.
6. If the project is not a Git repository, explain the limitation and allow a documented no-Git workflow only with the user's agreement.
7. Record the repository identity/path, base branch (if established), feature branch and branch-creation decision in `workflow.md`.
8. At the start of implementation, the implementation skill must verify the current repository and branch match `workflow.md` before modifying code. If they differ, stop and resolve the discrepancy with the user.
9. On resume, verify the target project and recorded branch before making changes. Never create a second branch just because a new session started.

The branch should be created **at feature initialisation** so specifications, plans, evaluations and code can all be version-controlled together. Branch creation is not a separate workflow stage and does not change the six core stages. Do not automatically commit, push, open PRs or merge branches.

## Stages and gates

1. **Requirements**: interactive elicitation, inspect relevant code, resolve ambiguity, produce `spec.md` with stable requirement IDs, scope, constraints, non-functional requirements, acceptance criteria, exclusions and open questions. Gate: explicit human approval.
2. **Implementation planning**: interactive design and task decomposition based on approved spec and codebase. Produce `plan.md` with task IDs, dependencies, risks, affected modules, and per-task verification. Gate: explicit human approval.
3. **Evaluation design**: define measurable acceptance scenarios mapped to requirement IDs, including positive, negative and boundary cases; choose automated tests, manual checks or metrics appropriately. Produce `evals.md`. Gate: explicit human approval. Do not change criteria silently after implementation.
4. **Implementation**: execute approved tasks incrementally, maintain task-level progress, write/update tests as appropriate, and record changes. Gate: planned tasks complete and evidence recorded. Do not silently change approved scope.
5. **Verification**: run applicable local unit, integration, regression and static/build checks; record commands and actual outcomes. Gate: required checks pass; on failure return to implementation with concrete findings.
6. **Evaluation**: execute previously defined acceptance evaluations; record actual evidence and unmet criteria. Gate: criteria satisfied or explicit, documented human decision on exceptions; failures return to implementation or approved specification revision.
7. **PR preparation and handoff (optional)**: review the final diff, check for unintended changes, summarise implementation and verification evidence, identify known limitations, and prepare a pull-request description. Do not create or push a PR without explicit user authorisation. Gate: handoff artifact complete or stage explicitly skipped. **Do not run CI/CD or deploy as part of this workflow.** Project-specific GitHub Actions workflows own CI/CD independently.

## Control document schema (`workflow.md`)

Create a practical Markdown template containing:

- Feature ID, original description, creation date (only if actually known), repository path/identity, base branch, feature branch, overall status and current stage.
- A six-stage core checklist plus an optional seventh PR-handoff stage with status vocabulary: `pending`, `in_progress`, `awaiting_approval`, `approved`, `completed`, `failed`, `blocked`.
- For each stage: skill name, required inputs, expected output, completion criteria, approval requirement and current status.
- References to relative artifact paths, not copied artifact bodies.
- Approval ledger: stage, explicit decision, evidence/short note and date only when available. **Do not treat file creation or an agent's assertion as user approval.**
- Current task, next concrete action, blockers and a short handoff summary for a fresh session.
- Verification/evaluation evidence links and relevant commands/results.
- Optional short decision log; keep detailed design discussions in the appropriate artifact.

Maintain a single authoritative `Current stage` and ensure checklist and stage details remain consistent. Update `workflow.md` after meaningful progress and before ending any session. Never mark a stage complete without checking its gate. On changes to approved artifacts, invalidate/revisit dependent approvals as appropriate.

## Session semantics

- **One stage per session by default.** On reaching an approval gate, ask the user and record their response. After approval, update the document to point to the next stage, provide a short handoff, and **stop rather than automatically performing the next stage**. The user starts a fresh session with `/feature-resume <id>`.
- A session may resume partway through a stage. Read the control document, current-stage artifacts and relevant repository files. Avoid loading all prior conversations.
- During an interactive stage, continue asking focused questions and refining the artifact until approval. Do not assume silence means approval.
- If context grows too large mid-stage, update the handoff and invite a fresh session without losing progress.
- This design intentionally does **not** automatically create independent sessions. Do not claim otherwise.

## CI/CD boundary

CI/CD is intentionally outside the agentic feature workflow. Each project owns its GitHub Actions configuration under `.github/workflows/` (for example `ci.yml` and `deploy.yml`). Local verification and evaluation are part of the agentic workflow; independent CI checks, builds, release gates and deployment are handled by GitHub Actions and repository policies. Do not create or modify GitHub Actions YAML files as part of installing this global workflow. Do not mark remote CI as passed based on local test results. If the user requests CI/CD configuration later, treat that as a separate project-specific task.

## OpenCode implementation details

- OpenCode discovers global commands in `~/.config/opencode/commands/` and global skills in `~/.config/opencode/skills/`.
- Use Markdown command files with optional YAML frontmatter and `$ARGUMENTS`; keep their bodies short and delegate to the workflow skill.
- Each `SKILL.md` needs valid YAML frontmatter with lowercase hyphenated `name` matching its directory and a descriptive `description`.
- Do not introduce mandatory model IDs, custom agents, MCP servers, plugins or Python scripts for v1.
- Do not overwrite `opencode.json` unless genuinely necessary. Use the built-in skill mechanism.
- When working in `~/.config/opencode/`, distinguish the configuration repository from the **target project**: feature instances must be created only in the project from which `/feature` is invoked. If invoked in the config directory, explain this and do not create a feature instance there unless explicitly requested.

## Quality checks and delivery

1. Create all listed command, skill and template files with substantial, actionable content, not placeholders for the implementation instructions.
2. Check YAML frontmatter, names, relative paths, status transitions and consistency of stage gates.
3. Inspect existing configuration and avoid destructive changes. Verify that Git branch initialisation, dirty-tree handling, branch reuse, and branch checks on resume/implementation are specified consistently.
4. Provide a concise inventory of files created/modified and example usage:
   - `/feature add a csv parser` (safely creates/selects `feature/csv-parser` when appropriate)
   - approve requirements, close session
   - open fresh session in the project
   - `/feature-resume csv-parser`
5. Explain honestly that the next session is user-started, while stage selection is document-driven.
6. If feasible, exercise a dry-run against a disposable test project without deploying or modifying unrelated repositories.

## References for compatibility checks

- OpenCode commands: https://opencode.ai/docs/commands/
- OpenCode skills: https://opencode.ai/docs/skills/
- Agent Skills format: https://agentskills.io/specification

Implement the system now, then report what was actually created and what remains untested.
