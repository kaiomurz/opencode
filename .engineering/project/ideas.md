# Ideas: opencode

- Project workflow: `workflow.md`
- Agreement rule: record an idea only after discussing it with the user and obtaining agreement. This includes suggestions from the agent.

## Recorded ideas

| Idea ID | Idea | Origin | Status | Rationale | Reconsideration trigger | Resulting records |
| --- | --- | --- | --- | --- | --- | --- |
| I1 | Build a Python CLI to distribute the resources with package managers and a bootstrap script | Initial project plan | rejected | Superseded by the decision to keep a simple cloneable OpenCode configuration repository; Git clone and pull meet the need | Manual cloning or updating becomes burdensome or another distribution method is explicitly requested | `architecture.md` D1, D2 |
| I2 | Add automated configuration merging and comment-preserving JSON handling | Initial project plan | rejected | No installation tooling exists; users edit `opencode.json` directly in the cloned repository | Automated configuration management is explicitly requested | `architecture.md` D1 |
| I3 | Add mappings for other agent products and native plugin manifests | Initial project plan | rejected | The project targets OpenCode only and is cloned as its configuration directory | Support for another agent product is explicitly requested | `architecture.md` D1, D2 |
| I4 | Add an uninstall command, tracking manifest and duplicate collision policy | Initial project plan | rejected | The clone is the installation; Git handles updates and conflicts | Distribution tooling is reintroduced | `architecture.md` D1 |

## Review triggers

Relevant ideas are reviewed after each ticket, before milestone planning, during an architecture revision and on request. All outstanding ideas are reviewed at milestone boundaries.

## Change notes

- none
