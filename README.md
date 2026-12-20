# Git Workflow Practice

A structured sandbox repository for practicing collaborative Git and GitHub workflows commonly used in engineering teams.

## Overview

This repository focuses on maintaining a clean commit history and reliable collaboration habits through isolated Pull Requests. Each exercise is scoped to its own branch and PR so diffs can be reviewed, discussed, and rolled back independently without disrupting `main`.

## Covered Practices

- **Feature Branching:** Isolating changes on dedicated branches before integrating into `main`.
- **Pull Requests & Code Review:** Writing concise PR summaries, inspecting diffs, and handling review requests.
- **Collaborative Commits:** Attributing shared contributions with Git `Co-authored-by` trailers.
- **Safe Rollbacks:** Undoing merged changes cleanly via `git revert` while preserving commit history.
- **Q&A Discussions:** Documenting workflow questions and solutions in GitHub Discussions.

## Exercises

| Exercise | Focus Area | Documentation |
| :--- | :--- | :--- |
| **Feature Branch Review** | Reviewing diffs and integrating changes via Pull Request | [docs/branch-review.md](docs/branch-review.md) |
| **Undo a Merged Change** | Safely reverting a merged PR without rewriting history | [docs/revert-practice.md](docs/revert-practice.md) |

## Standard Workflow

1. Create a descriptive branch from `main` (e.g., `docs/update-readme`, `feat/workflow-guide`).
2. Keep commits atomic with clear, imperative commit messages.
3. Open a Pull Request explaining the change and assign reviewers when applicable.
4. Merge into `main` once verified, and delete stale branches to keep the repository tidy.
