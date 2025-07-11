# CI/CD Pipeline Documentation
This repository uses a modular GitHub Actions-based CI/CD system to automate testing, semantic versioning, and releases, with extra security controls for version bump automation.

## Main Workflow: CI Pipeline
File: `.github/workflows/ci.yml`

### Trigger Events
- Manual dispatch
- Push to `main`
- Pull Requests

### Concurrency
- One run per branch/ref at a time (superseded runs are canceled)

## Jobs & Logic
1. `bump_version_check`
- Type: Reusable workflow ([.github/workflows/bump-version.yml](https://github.com/decentraland/launcher-rust/wiki/.github/workflows/bump-version.yml))
- Purpose:
  - Detects if a version bump is needed.
  - Outputs:
    - `bump`: The type of bump (major, minor, patch, none)
    - `version`: New version string, if any
    - `should_run_tests_and_release`: true if further validation/release is needed
  - Security:
    - Only allows version bumps from the designated bot (`44584806+decentraland-bot@users.noreply.github.com`).

2. `typechecking`
- Runs if: `should_run_tests_and_release == 'true'`
- Needs: `bump_version_check`
- Type: Reusable workflow (`typechecking.yml`)
- Purpose: Runs static type checks.

3. `tests`
- Runs if: `should_run_tests_and_release == 'true'`
- Needs: `bump_version_check`
- Type: Reusable workflow (`tests.yml`)
- Purpose: Runs the test suite.

4. `comment_start`
- Needs: `typechecking`, `tests`
- Runs on: PRs only
- Purpose: Comments "requested" build status on PRs at build start.

5. `draft_release`
- Runs if: `should_run_tests_and_release == 'true'`
- Needs: `typechecking`, `tests`
- Type: Reusable workflow (`release.yml`)
- Purpose:
  - Builds and uploads release artifacts.
  - Runs in dry-run mode if not on a main branch or no real bump.
  - Uses secrets for secure signing, AWS, Sentry, etc.

6. `comment_end`
- Needs: `draft_release`
- Runs on: PRs only (always runs, even on failure)
- Purpose: Posts "completed" status on PRs with release result.

7. `check_release_status`
- Needs: `draft_release`
- Runs: Always (even if `draft_release` failed/skipped)
- Purpose:
  - Marks workflow failed if `draft_release` failed.
  - Success if release succeeded or was skipped.


***


## Workflow: `Bump Version`
File: `.github/workflows/bump-version.yml`

### Core Logic & Security
- Purpose
  - Automate version bumping based on semantic commit history.
  - Restrict actual bumping to commits made by the trusted bot only.

### Steps
1. Checkout
- Pulls the full `main` branch with tags for accurate diff/versioning.

2. Check if we should skip version bump
- Skips unless the event is a push to `main`.
- Gets last commit message and author email.
- Skips bump if last commit is a bump and the author is `decentraland-bot` (`44584806+decentraland-bot@users.noreply.github.com`).
- If not by the bot, continues—prevents spoofing and accidental triggers.

3. Determine and bump version from commits
- Determines next semantic version based on commit messages since last tag.
- Runs update script to increment all version fields.
- Stores new version in outputs.

4. Commit changes
- Commits the bump as `github-actions[bot]`.

5. Create Pull Request for version bump
- Opens a PR from the bump branch to `main` as `decentraland-bot`.
- Only possible using a secure bot token.

6. Auto-approve PR & Enable auto-merge
- PRs from the bot are auto-approved and set to squash-merge for safety.

7. Evaluate if we should run tests and release
- Checks if running on a PR (not from a bump branch), or on a `main` push with a bump.
- Sets output flag for downstream jobs.