---
name: Git Release
description: Prepare release notes, version bumps, and GitHub releases
---

# Git Release

Use this skill when the user wants to cut a release or prepare release notes.

## Workflow

1. Read `references/release-policy.md` and follow it.
2. Inspect merged changes since the previous tag (for example,
   `git log --oneline <previous-tag>..HEAD`).
3. Summarize changes grouped as Features, Fixes, and Other.
4. Propose the version bump and release notes, and wait for approval before
   changing files.
5. After approval: bump the version, update the changelog, tag, and publish.
