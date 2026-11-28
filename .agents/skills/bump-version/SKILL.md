---
name: bump-version
description: Choose and apply the next maximiliamus/skills release version and update its changelog. Use for a patch, minor, major, or exact version bump. Do not use for Spec Kit Canon product version changes.
---

# Bump Version

Update the repository-level release version and changelog together. This skill
prepares release metadata; it does not commit, tag, push, or publish.

## Resolve The Target

Honor an explicit `patch`, `minor`, `major`, or exact stable version supplied
as `X.Y.Z` or `vX.Y.Z`. Store exact versions without the leading `v`.

Otherwise, inspect the full change set included since the latest reachable
release and choose the bump from its combined user impact:

- Patch for compatible fixes, documentation updates, or performance improvements.
- Minor for new skills or backward-compatible feature enhancements. While the
  current version is `0.x`, also use minor for breaking changes to skill
  contracts, command interfaces, or directory schemas.
- Major for breaking changes once the current version is `1.0.0` or later.
  Move from `0.x` to `1.0.0` only when the operator explicitly declares the
  first stable release.

Before writing either file, state the proposed version and why it was chosen.
Identify the changes that justify an inferred bump. Require the target to be
greater than the current `[project].version` in `pyproject.toml`.

## Apply The Bump

From the `maximiliamus/skills` repository root, inspect the worktree and ensure
`pyproject.toml` and `CHANGELOG.md` have no uncommitted changes. Preserve all
unrelated work. Require `[project].name = "maximiliamus-skills"`; stop instead
of modifying a different Python project.

Apply the repository changelog rule to every entry, whether it was written by
hand, promoted from `Unreleased`, or derived from commits. Low-level
implementation details do not belong in the changelog. Keep observable product
behavior and compatibility or migration information that users need; omit
internal design choices, refactors, tests, release mechanics, and versioning
policy.

Run the bundled helper with the chosen kind. This applies a patch bump.

```bash
python .agents/skills/bump-version/scripts/bump_version.py --kind patch
```

Set an exact version only when explicitly requested:

```bash
python .agents/skills/bump-version/scripts/bump_version.py \
  --version v0.2.0
```

Use `--dry-run` to resolve and preview the target without changing files.

The helper must:

- update only `[project].version` in `pyproject.toml`;
- keep a fresh empty `## [Unreleased]` section in `CHANGELOG.md`;
- promote reviewed Unreleased content to
  `## [X.Y.Z] - YYYY-MM-DD` when present;
- otherwise derive English release notes from local Conventional Commit
  subjects since the latest reachable lower SemVer tag;
- refuse invalid, non-increasing, already tagged, or already documented target
  versions before writing either file.

## Verify The Result

1. Read the updated version from `pyproject.toml`.
2. Confirm `CHANGELOG.md` contains exactly one matching release heading and a
   fresh `## [Unreleased]` section above it.
3. Read the complete release section and validate every entry against the
   repository changelog rule; do not accept derived commit subjects without
   curating them.
4. Confirm the working-tree changes introduced by the bump are limited to
   `pyproject.toml` and `CHANGELOG.md`.
5. Report the resolved version and changed files. Do not commit, tag, push, or
   create a GitHub Release.
