---
name: git-submodule-recovery
description: >-
  Diagnoses and repairs Git branch and submodule checkout problems, including
  stale submodule directories, Git LFS setup, and GitHub HTTPS authentication
  failures. Use for switching branches, updating submodules, or cleaning
  submodule state after a failed checkout.
---

# Git branch and submodule recovery

## When to use

Use when a branch switch leaves many submodules marked changed or untracked,
submodule update fails, or Git reports LFS or GitHub authentication errors.

## Safe procedure

1. Inspect the root and submodule status before changing anything:

   ```bash
   git status --short --branch --ignore-submodules=none
   git submodule status --recursive
   ```

2. Do not discard unknown work. If the user has not explicitly asked to delete
   local changes, offer to preserve them or ask what to do.

3. Fetch the target branch before switching. For a new local branch:

   ```bash
   git fetch origin <branch>
   git switch --track -c <branch> origin/<branch>
   ```

   For an existing local branch, use `git switch <branch>`.

4. Synchronize submodules to the gitlinks recorded by that branch:

   ```bash
   git submodule update --init --recursive
   ```

   Do not use `--force` unless the user explicitly authorized discarding local
   changes inside submodules.

5. Verify the current branch, root status, and recursive submodule status.
   The submodule status output should not contain `-`, `+`, or `U` prefixes.
   If the remote could not be fetched, say that only a cached remote reference
   was used; do not claim the branch is up to date.

## Troubleshooting

### Git LFS is missing

If Git reports that `git-lfs` is not found or cannot start its filter:

1. Check `git lfs version`.
2. On macOS, install Git LFS with the standard package manager:
   `brew install git-lfs`.
3. Configure the repository with `git lfs install --local`.
4. Retry the failed operation.

Do not delete or disable Git hooks, or skip LFS smudge by default. Skipping
smudge can leave pointer files in place of the actual assets.

### GitHub rejects HTTPS authentication

If fetch or submodule update fails with an authentication error for
`https://github.com`, do not retry with a password or put a token in a URL.
Check SSH authentication:

```bash
ssh -T -o BatchMode=yes -o ConnectTimeout=10 git@github.com
```

GitHub may return exit code 1 after successful authentication because it does
not provide shell access; the success greeting is the useful signal.

If SSH authentication succeeds, rewrite HTTPS URLs to SSH for each command only:

```bash
git -c url."git@github.com:".insteadOf=https://github.com/ fetch origin <branch>
git -c url."git@github.com:".insteadOf=https://github.com/ submodule update --init --recursive
```

This avoids changing persistent remotes or global Git configuration. If SSH
authentication also fails, stop and ask the user to configure GitHub access.

### Old submodule directories remain after a branch switch

Switching branches can leave old submodule directories behind as untracked
paths, especially when directories are not present in the target branch.

1. Inspect `git status` and list the exact untracked paths.
2. Verify each path is absent from the target branch tree with
   `git ls-tree HEAD -- <path>`.
3. Never run a repository-wide `git clean` for this recovery.
4. Only after explicit user approval, preview removal of the exact paths:

   ```bash
   git clean -ndff -- <path1> <path2>
   ```

5. If the preview contains only approved paths, remove those same paths:

   ```bash
   git clean -dff -- <path1> <path2>
   ```

The double `-f` can remove nested Git repositories. Keep the path list exact
and never skip the preview.

### User explicitly requests discarding changes and updating the branch

Only after explicit approval:

1. Fetch the branch from `origin` (use the SSH URL rewrite above if needed).
2. Confirm the current branch is the requested branch.
3. Reset tracked files to the fetched branch:

   ```bash
   git reset --hard origin/<branch>
   ```

4. Preview and remove only approved stale untracked paths as described above.
5. Reset submodules to the commits recorded by the branch:

   ```bash
   git submodule update --init --recursive --force
   ```

`reset --hard`, `git clean`, and submodule `--force` discard local data. Do not
run them without explicit user authorization.
