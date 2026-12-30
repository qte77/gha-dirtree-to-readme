# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html), i.e. MAJOR.MINOR.PATCH (Breaking.Feature.Patch).

Types of changes:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.

## [Unreleased]

### Changed

- `pytest.yaml` runs with a read-only token that is not kept in the checkout, and fails when `uv.lock` does not match
  `pyproject.toml` instead of updating it silently
- `pytest.yaml` also runs when only `uv.lock` changes, as in Dependabot's uv updates
- uv refuses packages younger than 3 days (`exclude-newer = "3 days"`) instead of everything released after
  2026-11-02, which made the Dependabot uv updates fail. Needs uv 0.9.17 or later
- Dependabot opens version updates once a month, one PR per ecosystem, major versions included
- `codeql.yaml` and `ruff.yaml` run on pull requests and on pushes to `main`, no longer on pushes to other branches
- CodeQL `init`, `autobuild` and `analyze` move together from codeql-action v4.39.3 to v4.39.5
  (`915412ff`). CodeQL refuses mixed versions across steps, so the three single-step Dependabot
  bumps each failed Analyze. Dependabot now groups `github/codeql-action*` into one PR
- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `publish-release.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump stops when the base branch moved after its checkout (qte77/.github#82); Release notes drop a trailing `---` separator (qte77/.github#84)
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- Release flow moved to the `qte77/.github` reusables, pinned to the v0.1.2 tag commit (`@aeef158f…  # v0.1.2`) (#95):
  `bump-my-version.yaml` now only bumps (signed bump commit, `uv.lock` resynced, bump PR); the new `tag-release.yaml`
  tags `vX.Y.Z`, publishes the Release and moves the floating major tag once the bump PR is merged to `main`; the new
  `publish-release.yaml` re-publishes a given `vX.Y.Z` tag on dispatch. Tag and Release are no longer created on the
  unmerged bump branch, and a failed bump no longer deletes tags.

### Removed

- Unused docs plugins `mkdocs-gen-files`, `mkdocs-literate-nav` and `mkdocs-section-index` dropped from the `docs` dependency group. None is listed in `mkdocs.yaml`, and their latest releases pull in a new `properdocs` dependency

### Fixed

- `.claude/settings.json` names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so `commit-helper` did not install
- The Pages workflow builds and deploys in two jobs, so the deploy no longer starts in the same
  second as the artifact upload and fails with `No artifacts named "github-pages"`. Only the
  deploy job can write to Pages.
- The Pages workflow runs one deploy at a time, so an older build can no longer finish last and
  replace a newer site
- The floating `v<major>` tag moves only when the release tag is the highest `vMAJOR.Y.Z` tag, in both
  `tag-release` and `publish-release`. Re-publishing an older tag used to move it backward (since #123)
- Bump workflow passes `github.ref_name`, step outputs and workflow env values through `env:` and quotes them as shell variables instead of expanding `${{ }}` inside `run:`, closing the CodeFactor/zizmor `template-injection` findings
- "Deploy Docs" runs on the push to `main` instead of on closed pull requests. The `github-pages` environment only allows `main` and `dev-gh-pages` to deploy, so every `pull_request` run (ref `refs/pull/<N>/merge`) was rejected before any step started. The workflow also copies the extension-less `LICENSE` to `docs/LICENSE.md`, the name the mkdocs nav expects
- The manual `test-action` workflow checks out the ref it was dispatched on. It used to check out the repo's old name `qte77/dirtree-readme-action`, which resolves to this repo's default branch, so a run on a branch tested `main`. It now runs read-only, writes the tree to a file outside the checkout so it never commits or pushes, and fails if no tree was written
- `uv.lock` synced to the 1.1.2 project version, so `uv run --locked` (used by the docs build) no longer fails

### Security

- Pinned every remaining `uses:` ref in `.github/workflows/*` and `action.yaml` to its commit SHA (`actions/checkout@v7`, `callowayproject/bump-my-version@1.4.1`, `github/codeql-action/{init,autobuild,analyze}@v4`, `actions/configure-pages@v6`, `astral-sh/setup-uv@v7`, `actions/upload-pages-artifact@v5`, `actions/deploy-pages@v5`, `astral-sh/ruff-action@v3`, `actions/setup-python@v6`), required by the org's new SHA-pinning Actions policy. No version changes.
- `uv.lock`: `wcmatch` 11.2 -> 13.0.2 (a transitive dependency via `mkdocs-awesome-pages-plugin`, docs group) for GHSA-5fhc-4v76-7q52 (Dependabot alert 27); `bracex` 3.2 -> 3.4 follows. Lockfile only.

---

## [1.1.2] - 2026-11-09

### Security

- Dependency security update in `uv.lock`: certifi 2026.10.23, urllib3 2.8.0, mkdocs-material 9.8.0, pymdown-extensions 11.0.2 (kept below 12, which breaks the mkdocstrings build). The uv `exclude-newer` cutoff moves from 2026-05-13 to 2026-11-02, since the fixed releases are newer than the old cutoff

### Changed

- Dependabot uses its `uv` ecosystem instead of `pip` for this uv-managed project; `.gitignore` lists `.claude/settings.local.json`
- Ruff lint enables the `S` (flake8-bandit) rule set; `tests/*` ignore `S101`
- `main()` raises `FileNotFoundError`, `_is_path_in_exclude` raises `TypeError`, and `write_to_file` raises `ValueError` instead of using `assert` (which `python -O` strips)
- README follows the qte77 doc-structure canon (What → How → Why → Refs → License); inputs and environment-variable tables moved to `docs/configuration.md`

---

## [1.1.1] - 2026-03-23

---

## [1.1.0] - 2026-03-23

### Changed

- `callowayproject/bump-my-version` `@0.29.0` → `@1.2.7`
- `actions/checkout` `@v4` → `@v6`
- `github/codeql-action` `@v3` → `@v4`
- Bump workflow creates GitHub Release and updates floating major tag
- Cleanup script includes release deletion

### Added

- `github-actions` ecosystem to dependabot

### Removed

- Orphaned `summarize-jobs-reusable.yaml`

---

## [1.0.0] - 2026-03-17

### Added

- `main()` function in `src/app.py` for testability
- Tests for `main()` in `tests/test_app.py`
- Usage section, inputs table, and environment variables table in README
- Input descriptions in `action.yaml` for marketplace validation

### Changed

- Renamed action to "GHA Dirtree to Readme"
- Pytest CI workflow now uses `uv` instead of pip
- Moved pytest `pythonpath` config into `pyproject.toml`

### Removed

- Stale `Dockerfile` (action is composite, not Docker)
- Unused `pydantic` dev dependency
- Non-standard fields from `action.yaml` (`repo`, `keywords`, `permissions`, `type`)

### Fixed

- `write_to_file` silently skipping insertion when markers are consecutive (no content between)
- Test assertions in `test_utils.py`: trailing space in `_get_tree_theme('sh')`, `deque` return type, dead `write_to_file` assertions
- Badge URLs in README: `dirtree-readme-action` → `gha-dirtree-to-readme`
- `test_get_write_positions_in_file` indentation causing marker mismatch
- CI pytest workflow now caches uv dependencies

---

## [0.2.2] - 2025-01-02

### Added

- Basic tests for all functions

---

## [0.2.1] - 2025-01-01

---

## [0.2.0] - 2025-01-01

### Added

- Push and PR

### Changed

- From `pip` to `uv` for test and docs
- Action from `Dockerfile` to `composite`
