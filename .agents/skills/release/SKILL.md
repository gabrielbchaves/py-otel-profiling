---
name: release
description: Release a new otel-profiling version by bumping its uv-managed version, tagging the merged commit, and monitoring the GitHub Actions release workflow.
disable-model-invocation: true
---

# Release otel-profiling

Releasing publishes the package to PyPI and creates a GitHub Release. Do not push a release tag unless the user has explicitly approved publishing that version.

## Release mechanism

- The package version is in `[project].version` in `pyproject.toml`; `uv.lock` also records the project version.
- Versions use Semantic Versioning. Tags are `v<version>` (for example, `v0.3.0`); the GitHub Release title is `<version>`.
- `.github/workflows/release.yml` runs for pushed tags matching `v*`. It installs dependencies, runs mypy and tests, builds the distributions, publishes them to PyPI through GitHub Actions, and creates the GitHub Release with generated notes.
- Do not create the GitHub Release manually or publish with `uv publish`; pushing the tag is the workflow trigger.

## 1. Prepare and merge the version bump

1. Fetch the latest `main` and verify the working tree is clean. Review the changes since the previous release and check that the proposed version is not already tagged:

   ```console
   git fetch origin --tags
   git status --short --branch
   git tag --list 'v*' --sort=-version:refname
   ```

2. Choose a version with the user: patch for fixes, minor for backward-compatible features, major for breaking changes. Do not assume the release version without confirmation.
3. On a release-preparation branch based on current `main`, update `CHANGELOG.md` using Keep a Changelog:
   - Review all changes since the previous release and move the entries under `[Unreleased]` into a new `## [<version>] - <today, YYYY-MM-DD>` section.
   - Keep an empty `[Unreleased]` section at the top.
   - Update the `[Unreleased]` comparison link to `compare/v<version>...HEAD` and add a version link comparing the previous tag to `v<version>`.
   - Use the existing categories and concise, user-facing descriptions. Do not omit notable changes or include changes that are not part of this release.
4. Set the selected version and refresh the lockfile:

   ```console
   uv version <version>
   uv lock
   ```

   Replace `<version>` with the confirmed numeric version, without a leading `v`. Review both `pyproject.toml` and `uv.lock`.
5. Run the same checks as CI and build the distributions:

   ```console
   uv sync --frozen
   uv run pre-commit run --all-files
   uv run mypy src/otel_profiling
   uv run pytest tests/
   uv build
   ```

6. Commit and open a pull request containing the changelog and version bump. Wait for it to be merged; do not merge it yourself. Continue only after verifying the merge and that CI passed on the updated `main`.

## 2. Tag and publish

1. Fetch `main` and tags again. Confirm the working tree is clean, the release commit is on `origin/main`, and neither the local nor remote repository already has `v<version>`. Tag the exact merged commit, not a local release branch or an unverified `main` tip.
2. Before pushing the tag, ask the user to confirm the exact version and that this will publish it on PyPI. Stop if they do not confirm.
3. Create and push an annotated tag on the verified release commit:

   ```console
   git tag -a v<version> -m "v<version>" <release-commit>
   git push origin v<version>
   ```

4. Monitor the workflow started by the tag:

   ```console
   gh run list --workflow release.yml --limit 5
   gh run watch <run-id>
   ```

   Report the result and link the run. On success, verify the GitHub Release exists with `gh release view v<version>` and the package version is available on PyPI.

## If something goes wrong

- If tests, type checking, or the build fail, report the failure and do not treat the release as complete.
- If the workflow fails before publishing, diagnose and fix the issue before attempting recovery. Check the workflow and package index state first; do not delete or recreate a release tag or GitHub Release without establishing whether the version was published.
- Once a version has been uploaded to PyPI, it cannot be overwritten. Report the published state and coordinate a new version if a correction is needed.
