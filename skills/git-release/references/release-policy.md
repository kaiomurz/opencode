# Release policy

- Use semantic versioning: `MAJOR.MINOR.PATCH`.
- `MAJOR`: breaking public API changes.
- `MINOR`: backward-compatible features.
- `PATCH`: backward-compatible fixes and documentation.
- Tags are `v<version>`, for example `v1.4.2`.
- Never release from a dirty working tree; require a clean tree and passing CI.
- Never rewrite or delete an existing tag.
- Keep changelog entries user-facing; omit internal-only refactors.
