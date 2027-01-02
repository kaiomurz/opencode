---
description: Record an idea in the current project's ideas.md
---

Record this idea in the current project's `.engineering/project/ideas.md`:

$ARGUMENTS

- If the idea text is empty, ask the user for the idea and do not edit any file.
- If `.engineering/project/ideas.md` does not exist, create it from `~/.config/opencode/project-workflow-templates/ideas.md`. Replace `{{project-id}}` with the current project directory name and replace the template placeholder line.
- Add the idea as a new row at the end of the table with the next sequential ID (use the highest existing ID plus one, or `I1` when the table is empty).
- Preserve all existing rows and the table header.
- Report the idea ID and the file path after updating the file.
