# Universal Resource Installer Plan

## Goal and constraints

- One CLI, `agents`, installs resources from this repo for OpenCode first, with a table-driven registry for other harnesses later.
- Distribution: Python package installable with pipx or uvx from git, plus a `curl` bootstrap script. No npm.
- Scopes: global default (`~/.config/opencode`), project optional (`.opencode` plus project `AGENTS.md`).
- Install copies files and never overwrites an existing target. Duplicate-name collision handling is deferred; first cut skips and reports.
- Installer merges the guidelines glob into existing OpenCode config, creates one only if absent, and never rewrites JSONC containing comments.

## Phase 1: Secret and repository cleanup

- [ ] Untrack `github_token`, `service.json`, `opencode.json.bak.20261211184352`, and `.DS_Store` files without deleting your local token and service files from disk.
- [ ] Add `.gitignore` covering local secrets, backups, `.DS_Store`, and Python build artifacts.
- [ ] Purge those paths from all git history, then force-push with lease. Verify `git log --all --name-only` has no matches, while local secret files remain present and untracked.
- [ ] Flag that the earlier API key removed from `opencode.json` may still exist in old commits; it should be rotated along with the token.

## Phase 2: Package skeleton and bundled resources

- [ ] Add root `pyproject.toml` defining distribution and command `agents`, Python stdlib only at runtime.
- [ ] Add package under `src/agents/` with clear module boundaries:
  - [ ] `cli.py`: argument parsing and reporting.
  - [ ] `harnesses.py`: harness registry and path resolution.
  - [ ] `config.py`: pure config merge logic.
  - [ ] `installer.py`: resource discovery, planning, and file operations.
- [ ] Bundle resource files as package data so pipx and uvx installations still contain them: `skills/`, `commands/`, `guidelines/`, and `AGENTS.md` mapped into the installed package. Repo root stays the editable source of truth; build configuration maps them into the wheel.
- [ ] Confirm installing from a built wheel works in an isolated environment; a git checkout alone is not enough because pipx installs a built wheel.

## Phase 3: OpenCode mapping and install planning

- [ ] Define OpenCode layout for both scopes:
  - [ ] Global resources under `~/.config/opencode`: `skills/`, `commands/`, `guidelines/`, `AGENTS.md`.
  - [ ] Project resources under `.opencode`: `skills/`, `commands/`, `guidelines/`, plus `AGENTS.md` at project root.
- [ ] Keep path planning and skip decisions in pure functions independent of the filesystem, so they can be unit-tested.
- [ ] Copy skill directories recursively, commands, guidelines, and `AGENTS.md`. Skip any existing target path, report it, and continue.
- [ ] Report a clear summary of installed and skipped paths. Re-running must be idempotent and never duplicate config entries.

## Phase 4: OpenCode config handling for guidelines

- [ ] Resolve existing config in precedence order, supporting `opencode.json` and `opencode.jsonc`.
- [ ] For JSON configs: parse, preserve all unrelated keys, and add the scope-appropriate guidelines glob (`~/.config/opencode/guidelines/*.md` globally, `.opencode/guidelines/*.md` for a project). Handle missing, string, and array forms of `instructions`; append only if not already present. Write atomically.
- [ ] If no config exists, create minimal config with `$schema` and the `instructions` entry.
- [ ] For JSONC containing comments, leave the file untouched and print the exact entry to add.
- [ ] If the existing config cannot be parsed or has an unexpected shape, leave it untouched and report the issue.

## Phase 5: CLI and curl bootstrap

- [ ] Implement `agents install --harness opencode [--global|--project]`, with global as default and useful `--help` text.
- [ ] Reject unknown harnesses with a clear list of supported ones.
- [ ] Add `install.sh` at repo root. It prefers pipx, falls back to uvx, and forwards arguments to `agents install`. Usage: `curl -fsSL .../install.sh | sh -s -- --harness opencode`.
- [ ] Document direct pipx and uvx commands alongside the curl command.

## Phase 6: Tests and verification

- [ ] Unit-test pure functions with failure paths: layout mapping, skip detection, config merge for missing/string/array/invalid shapes, JSONC detection, and duplicate instruction prevention.
- [ ] Integration-test in temporary HOME and project directories: fresh global install, fresh project install, existing config preservation, JSONC untouched warning, no-overwrite behavior, and idempotent re-runs.
- [ ] Validate the bundled wheel contains all resources and that an isolated installation can locate them.
- [ ] Check `install.sh` syntax and run a smoke installation from a local package.
- [ ] Perform one OpenCode smoke test in a temporary project confirming skills, commands, guidelines, and `AGENTS.md` are discoverable.
- [ ] Confirm secret purge in git history and verify no unintended file changes.

## Phase 7: Documentation and release readiness

- [ ] Add README covering purpose, install methods, supported harnesses, scopes, merge/skip behavior, and how to update.
- [ ] Add MIT `LICENSE` unless you prefer otherwise.
- [ ] Review the full diff for stray files and commit. Push history cleanup with lease as approved.

## Deferred decisions

- [ ] Duplicate skill, command, and guideline collision policy and update flow.
- [ ] Uninstall command and tracking manifest.
- [ ] Additional harness mappings.
- [ ] Native plugin manifest support for Claude, Codex, and Copilot marketplaces.
