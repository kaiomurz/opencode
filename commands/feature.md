---
description: Start or resume a document-driven feature workflow
---

Load the `feature-workflow` skill and follow its **Initialise feature** procedure for this request:

$ARGUMENTS

If the arguments unambiguously identify an existing feature, resume it rather than creating a duplicate. If ambiguous, list the matches and ask which feature is intended. Create feature state only in the target project repository, never in the global OpenCode configuration directory unless the user explicitly confirms that repository as the target.

The arguments may be a feature description or a project ticket reference such as `#14` or `local T01`. When the target repository contains a project workflow, the workflow resolves the reference, reads the approved project documents and records the ticket in the feature control document.
