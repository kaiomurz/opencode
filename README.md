# OpenCode Config Resources

A personal collection of skills, commands, guidelines and workflow templates. Point an agent at this repository and ask it to add the resources you want to your existing setup. Use the sample prompts for [OpenCode](#using-with-opencode) or [another agent harness](#using-with-another-agent-harness).

## Repository contents

| Path | Purpose |
| --- | --- |
| `skills/` | OpenCode skills for feature and project workflows, evaluation, verification, implementation, release and style analysis |
| `commands/` | Slash commands such as `/feature`, `/project`, `/project-resume`, `/review` and their resume/modify variants |
| `guidelines/` | Engineering guidelines loaded through the `instructions` glob in `opencode.json` |
| `feature-workflow-templates/` | Templates for feature workflow artifacts |
| `project-workflow-templates/` | Templates for project workflow artifacts |
| `AGENTS.md` | Global instructions for OpenCode sessions |
| `opencode.json` | The maintainer's OpenCode configuration; leave it out of imports |
| `.engineering/project/` | Project workflow control and defining documents for this repository |

## Using with OpenCode

Ask an agent to inspect your setup and import only the resources you choose. OpenCode discovers global skills and commands under `~/.config/opencode/` and project skills and commands under `.opencode/` in the project. The agent should check which locations your setup uses and account for any templates or instructions the selected resources rely on.

Replace the bracketed text with what you want to import:

```text
Import [the resources I want] from https://github.com/kaiomurz/opencode
into my [global OpenCode setup / OpenCode setup for this project].

Inspect the existing setup first. Identify any templates or instructions
the selected resources need, then show me the files and settings you
propose to add or change. Keep all unrelated settings as they are and do
not copy the repository's opencode.json. Ask before making changes.

After applying the approved changes, check that OpenCode can discover the
resources. Give me a short import record with the source commit and the
source and destination paths for each imported resource.
```

## Updating

For occasional updates, give the agent your import record and ask it to refresh only the resources you imported. If you update often or want to browse upstream changes yourself, keep a separate reference clone and run `git pull` there. Point the agent at that clone when requesting an update. Pulling into the reference clone does not change your active configuration.

```text
Review updates for the resources I imported from
https://github.com/kaiomurz/opencode (or use my separate reference clone).
Here is my import record: [source commit and source/destination paths].

Compare the original source, the latest source, and my current files.
Show me the proposed changes, flag local edits and upstream removals,
and ask before applying anything. Keep unrelated settings unchanged.
After applying the changes I approve, tell me which source revision each
updated resource now reflects.
```

## Using with another agent harness

The same approach works with other harnesses. Ask the agent to adapt the resources to the target harness's supported features and formats:

```text
Adapt [the resources I want] from https://github.com/kaiomurz/opencode
for my [global / project-local] configuration in [harness name].

Inspect the target harness's paths, formats and discovery rules, and check
my existing setup. Show me how you would adapt the selected resources and
which parts you would skip. Preserve unrelated settings, leave out the
repository's opencode.json, and ask before making changes.

After applying the approved changes, check that the harness can discover
the resources. Record the source commit and source and destination paths
so I can request updates later.
```

This works because the resources are mostly Markdown and plain configuration, but review the result and verify discovery in the target harness. Some content is OpenCode-specific:

- Command and skill frontmatter and slash-command behavior differ between harnesses.
- Workflow skills assume project documents under `.engineering/` and OpenCode commands such as `/project` and `/feature`; adapt or omit these when they do not fit the target harness.

## Contributions

This repository is public, but contributions are not accepted. Issues and pull requests are not accepted; you may fork the repository for your own use.

## Project records

Documents for this repository's own development planning live in `.engineering/project/`.
