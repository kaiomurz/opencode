# Product Definition: opencode

- Status: draft
- Project workflow: `workflow.md`
- Approved brief: `brief.md` (not yet approved)
- Approval reference: not yet approved

## Capabilities

| Capability | Classification | Notes |
| --- | --- | --- |
| Skills collection | MVP | `skills/` holds 20 skill directories with `SKILL.md` files |
| Commands collection | MVP | `commands/` holds slash commands for feature and project workflows and review |
| Guidelines and instructions | MVP | `guidelines/` is loaded through `opencode.json`; `AGENTS.md` holds global instructions |
| Workflow templates | MVP | `feature-workflow-templates/` and `project-workflow-templates/` hold artifact templates |
| Clone as global OpenCode configuration | MVP | Cloning the repository to `~/.config/opencode` makes resources available directly |
| Manual project-scope use | MVP | Relevant skills, commands or guidelines are copied into a project by hand |
| Automated installation tooling or packaged distribution | excluded | Direction changed to a simple cloneable repository |
| Automated configuration merging or comment-preserving JSON edits | excluded | Configuration is edited directly in the cloned repository |
| Support for other agent products or plugin manifests | excluded | Project targets OpenCode only |
| Uninstall commands, tracking manifests or collision policies | excluded | Git provides updates and conflict handling for the clone |

## MVP boundary

- Included in the MVP: this single repository containing skills, commands, guidelines, workflow templates, `AGENTS.md` and `opencode.json`, used by cloning it as `~/.config/opencode`, updated with `git pull`, with manual copying for project-scope use. Repository cleanup in milestone M1 is a prerequisite.
- Excluded from the MVP: automated installation, packaged distribution, bootstrap scripts, automated configuration merging, other agent products, plugin manifests, uninstall or tracking manifests, collision policies and automated project-scope installation.

## Product journeys

End-to-end MVP acceptance scenarios, defined here and evaluated from integration onwards.

| Journey ID | Journey | Expected outcome | Verification |
| --- | --- | --- | --- |
| PJ1 | Fresh clone as global OpenCode configuration | OpenCode loads skills, commands, guidelines and `AGENTS.md` from the cloned repository; `opencode.json` instructions glob points to `guidelines/*.md` | Manual check in OpenCode with a temporary or existing config directory |
| PJ2 | Update an existing clone | `git pull` updates resources; OpenCode uses the updated files without any build or installation step | Manual check after pulling a change |
| PJ3 | Use resources in a project | Needed skills, commands or guidelines copied into the project are available there; the source repository is unchanged | Manual check in a temporary project |
| PJ4 | Inspect tracked files for secrets and artifacts | Tracked files contain no tokens, local service files or OS artifacts | Git command check |

## Change notes

- none
