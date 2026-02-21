# Branch Protection – Main

This document explains how to enable branch protection on `main` so that **direct commits are blocked** and all changes must go through a pull request.

## Why block direct commits?

- **Code review** – every change gets a second pair of eyes before it lands on `main`.
- **CI checks** – automated tests and linters run before merging, catching issues early.
- **Audit trail** – PRs provide a clear history of *why* a change was made.
- **Collaboration** – team members can discuss changes in one place.

## How to set it up (GitHub Settings)

1. Go to **Settings → Rules → Rulesets** (or **Settings → Branches** for classic branch protection).
2. Click **New ruleset** (or **Add branch protection rule**).
3. Set **Branch name pattern** to `main`.
4. Enable the following options:

| Setting | Recommended | Why |
|---|---|---|
| **Require a pull request before merging** | ✅ | Blocks direct pushes to `main` |
| **Require approvals** (≥ 1) | ✅ | Ensures code review |
| **Require status checks to pass** | ✅ | The `PR Check` workflow must pass |
| **Require branches to be up to date** | optional | Prevents merge of stale branches |
| **Do not allow bypassing the above settings** | ✅ | Applies the rules to admins too |

5. Under **Required status checks**, search for **Validate PR** (this is the job name defined in `.github/workflows/pr-check.yml`) and add it.
6. Save the ruleset.

## What happens after this?

- Pushing directly to `main` will be **rejected** by GitHub.
- All changes must be made on a feature branch and merged via a **pull request**.
- The PR must pass the `PR Check` workflow before it can be merged.

## Typical workflow

```bash
# 1. Create a feature branch
git checkout -b my-feature

# 2. Make changes and commit
git add .
git commit -m "Add new feature"

# 3. Push the branch
git push -u origin my-feature

# 4. Open a Pull Request on GitHub (or use gh CLI)
gh pr create --title "Add new feature" --body "Description of changes"

# 5. After review & checks pass → merge the PR on GitHub
```
