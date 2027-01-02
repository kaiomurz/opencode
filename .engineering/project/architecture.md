# Architecture: opencode

- Status: draft
- Project workflow: `workflow.md`
- Approved brief: `brief.md` (not yet approved)
- Approved product definition: `product.md` (not yet approved)
- Approval reference: not yet approved

## Current architecture

A Markdown resource repository and OpenCode configuration with no executable code:

- `skills/` — 20 OpenCode skill directories, each with a `SKILL.md`.
- `commands/` — OpenCode slash commands (`feature`, `feature-resume`, `project`, `project-resume`, `project-modify`, `review`).
- `guidelines/` — global engineering guidelines loaded through `opencode.json` (`~/.config/opencode/guidelines/*.md`).
- `AGENTS.md` — global project instructions.
- `feature-workflow-templates/` and `project-workflow-templates/` — workflow artifact templates.
- `opencode.json` — OpenCode configuration with the instructions glob, OpenRouter provider and GitHub MCP server.
- `.engineering/project/` — project workflow control and defining documents.

The repository is used directly as the local OpenCode configuration directory.

## MVP architecture

The same single repository, cloned as `~/.config/opencode`. There is no build step, runtime dependency, CLI or package. Resources are loaded directly by OpenCode from their directories, and updates arrive through Git. Project-scope use copies individual files into a project.

## Target architecture

The same simple repository model. No separate distribution layer or multi-product support is planned.

## Deployment and distribution

Distribution is a Git clone into `~/.config/opencode`. Updates use `git pull`. There is no server deployment, build artifact or package step. Local secrets and artifacts stay untracked and ignored.

## Technology recommendation

- Base language: Markdown (repository content); JSON for OpenCode configuration
- Recommended stack: the existing OpenCode resource layout and Git; no additional runtime
- Reason: OpenCode consumes the resources directly from its configuration directory. A clone gives the required installation and updates through Git, so extra tooling would add maintenance without changing usage.
- Approval reference: not yet approved

## Significant decisions

Decisions and their rationale are held here. The control document's decision log records the decision and links to the detail.

| Decision ID | Decision | Context | Rationale | Consequences |
| --- | --- | --- | --- | --- |
| D1 | Keep a simple cloneable repository with no CLI or packaged distribution | Direction changed from the earlier distribution idea | Resources are consumed directly by OpenCode; a clone is the installation | No build, package or automated installation; updates use Git |
| D2 | Clone the repository as the global OpenCode configuration directory | OpenCode reads global resources and configuration from `~/.config/opencode` | Single source of truth and matches the current local usage | Personal configuration and resources share one repository |
| D3 | Use manual copying for project scope | Projects can hold `.opencode` resources and root `AGENTS.md` | Avoids automated configuration logic | Users copy needed files by hand |
| D4 | Keep the repository root as editable source of truth | Resources live directly in the repository | No generated copies to synchronize | Editing the repository changes active configuration directly |
| D5 | Keep secrets and local artifacts untracked and ignored | Local token and service files exist alongside configuration | Prevents leaking credentials and keeps the repository reusable | Cleanup and rotation are tracked in milestone M1 |

## Deferred decisions

| Decision ID | Deferred decision | Why it can wait | Current limitation | Condition to revisit | Likely migration work |
| --- | --- | --- | --- | --- | --- |
| none | — | — | — | — | — |

## Change notes

- none
