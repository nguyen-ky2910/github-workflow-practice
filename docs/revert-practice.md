# Exercise 2 — Undo a merged change

On a disposable practice branch, make a small, visible change and record the commit ID:

```bash
git log -1 --oneline
```

To reverse that individual commit, use:

```bash
git revert <commit-id>
git log -2 --oneline
```

Verify that the previous file contents are restored and that the history records both the change and its revert. For a pull request merged on GitHub, the **Revert** button can open a follow-up pull request to review the reversal before merging it.
