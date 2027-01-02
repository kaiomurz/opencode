---
description: Move an idea into the current project's backlog
---

Move the idea with ID `$ARGUMENTS` from the current project's `.engineering/project/ideas.md` to `.engineering/project/backlog.md`.

- If `$ARGUMENTS` is empty, ask for the idea ID and do not edit any file.
- If no idea row matches the ID, report it and do not edit any file.
- If `.engineering/project/backlog.md` does not exist, create it from `~/.config/opencode/project-workflow-templates/backlog.md`. Replace `{{project-id}}` with the current project directory name and remove the template placeholder row.
- Show the idea text as the proposed ticket Description and let the user change it. Use the changed text if they provide one.
- Ask the user for the optional References and Depends on values. If a value is not given, write `none`.
- Add a new row at the end of the `Tickets` table with the next sequential ticket ID (use the highest existing ID plus one, or `T01` when the table is empty).
- Remove the idea row from `.engineering/project/ideas.md` and preserve the table header.
- Report the new ticket ID, the description and both file paths.
