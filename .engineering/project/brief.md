# Brief: opencode

- Status: draft
- Project workflow: `workflow.md`
- Approval reference: not yet approved

## Problem

This repository holds the OpenCode configuration and resource bundle: skills, commands, guidelines, workflow templates, `AGENTS.md` and `opencode.json`. It is meant to be a simple repository that a user clones as the global OpenCode configuration directory at `~/.config/opencode`. Future work needs a clear record of this purpose so that unnecessary distribution tooling is not introduced.

## Users and use cases

| User | Use case | Desired outcome |
| --- | --- | --- |
| OpenCode user (global) | Clone the repository as the global OpenCode configuration directory | OpenCode loads the skills, commands, guidelines and `AGENTS.md` directly from the cloned repository |
| Maintainer | Keep personal OpenCode resources and configuration in version control | Changes are tracked in Git and can be reused on another machine by cloning or pulling |
| Project-scope user | Use repository resources in one project | Needed skills, commands or guidelines are copied manually into the project |

## Desired outcomes and success measures

| Outcome | Success measure |
| --- | --- |
| Cloneable global configuration | After cloning the repository to `~/.config/opencode`, OpenCode discovers the skills, commands, guidelines and `AGENTS.md`; `opencode.json` references the guidelines glob |
| Simple updates | `git pull` updates resources and configuration without any build or installation step |
| Clean repository | Tracked files contain no secrets or local artifacts |
| Predictable scope | The repository contains Markdown resources and OpenCode configuration only, with no distribution tooling |

## Constraints

- The repository is cloned as the global OpenCode configuration directory.
- Project-scope use is manual copying; no automated project installation.
- The project targets OpenCode only.
- Markdown resources and JSON configuration stay directly editable; the repository root is the source of truth.
- Secrets and local files stay out of Git; changes require permission.

## Assumptions

- OpenCode reads global configuration and resources from `~/.config/opencode` and follows the instructions glob in `opencode.json`. Evidence: repository layout and `opencode.json`.
- Cloning the repository preserves the relative paths expected by `opencode.json`.
- Users can copy individual resources manually when they need them in a project.

## Non-goals

- Automated installation tooling, CLI commands or packaged distribution.
- Bootstrap scripts or package managers.
- Automated configuration merging or comment-preserving JSON edits.
- Support for other agent products, native plugin manifests or additional mappings.
- Uninstall commands, tracking manifests or duplicate collision policies.
- Automated project-scope installation.

## Open questions

| ID | Question | Status | Resolution |
| --- | --- | --- | --- |
| Q1 | Which license should the repository use? | open | No license chosen yet; MIT is a candidate |
| Q2 | What is the status of secret cleanup, history purge and API key rotation? | open | requires user decision; not yet recorded |

## Change notes

- none
