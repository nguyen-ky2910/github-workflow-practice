# Exercise 1 — Review a feature branch

Start with an up-to-date default branch and create a branch for one focused change.

```bash
git switch main
git pull --ff-only
git switch -c docs/example
```

After making the change, stage the intended files and inspect the staged diff.

```bash
git add -- path/to/changed-file.md
git diff --cached
git commit -m "Describe the change"
git push -u origin docs/example
```

On GitHub, open a pull request with `main` as the base and `docs/example` as the compare branch. Use **Files changed** to confirm the scope before merging.

Confirm co-author attribution appears before merging
Verify both avatars appear on the merged commit
