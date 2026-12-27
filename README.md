# Git & GitHub Engineering Journey

A hands-on reference repository for mastering Git version control, branching strategies, Pull Request workflows, and collaborative software engineering.

## Essential Git Workflow Cheat Sheet

### 1. Branching & Feature Development
```bash
git checkout main
git pull origin main
git checkout -b feature/descriptive-topic
```

### 2. Staging, Conventional Commits & History
```bash
git status -sb
git add -p
git commit -m "feat(module): concise summary of change"
git log --oneline --graph --decorate --all
```

### 3. Pull Requests via GitHub CLI (`gh`)
```bash
git push -u origin feature/descriptive-topic
gh pr create --base main --head feature/descriptive-topic --fill
gh pr merge --merge --delete-branch
```

### 4. Recovery & Inspection
```bash
git diff HEAD~1
git reflog
git stash push -m "work in progress"
```

### 5. Interactive Rebase, Bisect & Parallel Worktrees
```bash
# Squash or reorder local commits before opening a PR
git rebase -i origin/main

# Binary-search commit history to isolate a regression
git bisect start
git bisect bad HEAD
git bisect good v1.0.0

# Mount an isolated working tree for hotfixes without stashing current work
git worktree add ../hotfix-branch hotfix/critical-patch
git worktree list
```

### 6. Release Tagging, Cherry-Picking & Repository Hygiene
```bash
# Create an annotated release tag and push it to origin
git tag -a v2.1.0 -m "Release v2.1.0: production telemetry upgrades"
git push origin v2.1.0

# Backport a specific commit onto a maintenance branch with provenance reference
git cherry-pick -x <commit-sha>

# Prune deleted remote-tracking branches and inspect untracked artifacts safely
git fetch --all --prune
git clean -fdn
```

### 7. Blame Archaeology, Range Logs & Portable Patches
```bash
# Trace line-by-line authorship while ignoring whitespace-only formatting changes
git blame -w -L 10,40 src/main.py

# Inspect commits touching a specific function or file path
git log -L :calculate_gpa:app.py

# Export commits as portable ".patch" files and apply them cleanly with authorship intact
git format-patch -1 HEAD --stdout > hotfix.patch
git am < hotfix.patch
```

## Parallel Worktrees & Sparse Checkouts

```bash
# Check out a separate branch in a parallel directory without stashing current work
git worktree add ../hotfix-branch feature/urgent-fix
git worktree list
git worktree remove ../hotfix-branch

# Initialize sparse-checkout in cone mode for large monorepos
git sparse-checkout init --cone
git sparse-checkout set src/core tests/unit
```

### 9. Cryptographic Commit Signing & Non-Destructive Git Notes
```bash
# Sign commits and tags using SSH or GPG keys and verify signatures in history
git commit -S -m "feat(security): enforce cryptographic commit verification"
git log --show-signature -n 3

# Attach audit or CI benchmark metadata to a commit without changing its SHA-1/SHA-256 hash
git notes add -m "CI benchmark: 99.4% accuracy, 0 regressions" HEAD
git notes show HEAD
git log --show-notes -n 2
```

### 10. Pickaxe History Search & Regex Code Grepping
```bash
# Find commits that added or removed occurrences of a specific identifier ("pickaxe" search)
git log -S "compute_cardiometabolic_syndrome_index" --oneline

# Find commits whose diff matches a regular expression pattern
git log -G "def (compute|evaluate)_" --stat

# Fast indexed regex search across tracked files with line numbers and file headings
git grep -n --heading --break "FastAPI"
```

### 11. Submodules, Subtrees & Multi-Repo Dependency Pinning
```bash
# Pin an external repository at a deterministic commit as a Git submodule
git submodule add https://github.com/Saivi-9/cortex-cpp.git external/cortex-cpp
git submodule update --init --recursive

# Vendor a sub-project's history into a subdirectory without submodule metadata
git subtree add --prefix=vendor/shared-utils https://github.com/Saivi-9/python-for-ai.git main --squash
git subtree pull --prefix=vendor/shared-utils https://github.com/Saivi-9/python-for-ai.git main --squash
```

### 12. Offline Repository Bundles & Reproducible Release Archives
```bash
# Package an entire branch or commit range into a single offline portable bundle file
git bundle create repo-backup.bundle main
git bundle verify repo-backup.bundle

# Export a clean source tree tarball/zip for a tagged release without the .git directory
git archive --format=tar.gz --prefix=release-v2.1.0/ -o release-v2.1.0.tar.gz HEAD
```

### 13. Automated Conflict Resolution (`git rerere`) & Background Maintenance
```bash
# Enable Reuse Recorded Resolution so Git remembers how recurring rebase/merge conflicts were resolved
git config --global rerere.enabled true
git rerere status
git rerere diff

# Enable scheduled background repository maintenance (commit-graph, loose object prefetch, incremental repack)
git maintenance start
git maintenance run --task=commit-graph
```

### 14. Automated Regression Hunting (`git bisect`) & Reflog Recovery
```bash
# Binary-search commit history automatically using a test command to pinpoint regressions
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
git bisect run pytest -q
git bisect reset

# Inspect recent HEAD movements and recover commits after an accidental reset
git reflog -n 10
git switch -c recovery/restored-state HEAD@{2}
```

### 15. Partial Clones, Diff Range Audits (`git range-diff`) & Repository Health
```bash
# Clone a large repository on-demand without downloading historical file blobs upfront
git clone --filter=blob:none https://github.com/Saivi-9/git-journey.git

# Compare two versions of a rebased feature branch before force-pushing a PR update
git range-diff origin/main..feature/v1 origin/main..feature/v2

# Verify object database integrity and inspect packfile storage footprint
git fsck --full --strict
git count-objects -vH
```

### 16. Stash Branches, Worktree Pruning & Multi-Submodule Sync
```bash
# Promote a saved stash directly into a new branch and drop the stash entry if clean
git stash branch feature/recovered-work stash@{0}

# Prune stale worktree administrative metadata after deleting a worktree directory
git worktree prune --verbose

# Run a status or branch check across all initialized submodules in parallel
git submodule foreach --recursive 'git status -sb'
```

### 17. Non-Destructive Merge Pre-Checks (`git merge-tree`), `zdiff3` Conflicts & History Summaries
```bash
# Simulate a 3-way merge without touching the working tree or index (exit code > 0 means conflicts)
git merge-tree --write-tree main feature/my-branch

# Enable zealous 3-way conflict markers showing the common ancestor alongside incoming changes
git config --global merge.conflictStyle zdiff3

# Summarize non-merge commit counts by contributor and count commits ahead of main
git shortlog -sn --no-merges HEAD
git rev-list --count main..HEAD
```

### 18. Commit-Graph Acceleration & First-Parent PR History Auditing
```bash
# Build a serialized commit-graph with Bloom changed-path filters to speed up log/blame
git commit-graph write --reachable --changed-paths

# Inspect top-level Pull Request merge history on main without feature-branch noise
git log --first-parent --oneline -n 15

# Verify commit-graph integrity after maintenance runs
git commit-graph verify
```

### 19. Ignore Bulk Formatting in Blame & Word-Level Diff Inspection
```bash
# Configure a repository-wide ignore-revs list so formatting PRs do not obscure git blame
git config blame.ignoreRevsFile .git-blame-ignore-revs
git blame --ignore-revs-file .git-blame-ignore-revs src/main.py

# Review prose or inline code changes with word-level color diffs and compact commit stats
git diff --word-diff=color HEAD~1
git show --stat --oneline HEAD
```

### 20. Release Versioning (`git describe`) & Cherry-Pick Equivalence Audits
```bash
# Generate a deterministic human-readable version string from the nearest annotated tag
git describe --tags --always --dirty

# List commits on a feature branch whose patch-equivalent is not yet on main
git log --cherry-pick --right-only --no-merges --oneline main...feature/my-branch

# Compute a stable patch-id hash to detect identical diffs across rebased branches
git show HEAD | git patch-id --stable
```

### 21. Commit Ancestry Audits (`git merge-base`, `git rev-list`) & Safe History Rewriting
```bash
# Find the common ancestor commit between two branches and verify ancestry in CI scripts
git merge-base main feature/my-branch
git merge-base --is-ancestor <commit-sha> main && echo "Included in main"

# Count commits unique to each side of a diverged branch pair
git rev-list --left-right --count main...feature/my-branch

# Inspect the largest historical blobs before cleaning sensitive or oversized files with git-filter-repo
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | sort -k3 -n | tail -10
git filter-repo --path secrets.env --invert-paths
```

### 22. Safe Force-Pushing (`--force-with-lease`), Custom Refspecs & Shared Git Hooks
```bash
# Safely update a rebased remote branch only if no upstream commits were pushed since your last fetch
git push --force-with-lease --force-if-includes origin feature/my-branch

# Fetch a GitHub Pull Request into a local branch directly via a custom refspec
git fetch origin pull/42/head:pr-42
git switch pr-42

# Share version-controlled Git hooks across a team and audit where each config value originates
git config core.hooksPath .githooks
git config --show-origin --list
```

### 23. Conditional Identity Configs (`includeIf`), `.gitattributes` Normalization & Ignore Diagnostics
```bash
# Automatically load a work-specific identity config for repositories under ~/work/
# (~/.gitconfig)
# [includeIf "gitdir:~/work/"]
#   path = ~/.gitconfig-work

# Re-normalize tracked files after updating line-ending rules in .gitattributes
git add --renormalize .
git status -sb

# Trace exactly which .gitignore rule excludes a path and inspect staged index modes
git check-ignore -v build/output.log
git ls-files --stage
```

### 24. Conflict Stage Extraction, `.mailmap` Normalization & Shallow Clone Recovery
```bash
# Inspect base (:1:), ours (:2:), and theirs (:3:) versions of a conflicted file during a merge or rebase
git show :1:src/config.ts
git show :2:src/config.ts
git show :3:src/config.ts

# Verify canonical contributor identities configured via .mailmap for clean shortlog attribution
git check-mailmap "Old Name <old@example.com>"
git shortlog -se --no-merges HEAD

# Check whether a CI clone is shallow and fetch complete commit history on demand
git rev-parse --is-shallow-repository
git fetch --unshallow
```

### 25. Fixup Autosquashing, Stacked Branch Rebasing (`updateRefs`) & Cross-Ref `git restore`
```bash
# Record a targeted fixup commit during PR review and fold it automatically on rebase
git commit --fixup=<target-commit-sha>
git rebase -i --autosquash origin/main

# Keep dependent stacked branches synchronized automatically during an interactive rebase
git config --global rebase.updateRefs true
git rebase --onto main old-base feature/stacked-child

# Restore a file from another branch without switching HEAD, or unstage specific changes
git restore --source=origin/main -- src/config.ts
git restore --staged src/config.ts
```

### 26. Structured Commit Trailers, Automated Rebase Execution (`--exec`) & Orphan Branches
```bash
# Append structured trailers (Co-authored-by, Reviewed-by, Signed-off-by) and query them cleanly
git commit -s --trailer "Reviewed-by: Team Lead <lead@example.com>" -m "feat(api): add rate limiter"
git log -n 5 --format="%h %s %(trailers:only,unfold)"

# Run the test suite automatically after every rebased commit to verify intermediate history stays green
git rebase -i --exec "pytest -q" origin/main

# Start a completely new root history (e.g. gh-pages or docs archive) with no shared parent commits
git switch --orphan gh-pages
```

### 27. Worktree Locking, Safe Untracked Cleanup & Signed Tag Verification
```bash
# Lock a linked worktree on removable/external media so `git worktree prune` will not delete it
git worktree lock ../hotfix-branch --reason "Active release validation on external drive"
git worktree unlock ../hotfix-branch

# Preview untracked files and directories before interactively pruning build artifacts
git clean -fdn
git clean -fdi

# Verify cryptographic GPG/SSH signatures on annotated release tags before deployment
git tag -v v2.1.0
```

### 28. Object Database Packing, Garbage Collection & Unreachable Pruning
```bash
# Consolidate loose objects and optimize delta compression across packfiles
git gc --aggressive --prune=now

# Repack all objects into a single packfile and remove redundant packs
git repack -a -d -f --depth=250 --window=250

# Preview and prune unreachable objects older than a safe retention window
git prune --dry-run --expire=2.weeks.ago
```

### 29. Automated Regression Hunting (`git bisect run`) & Non-Mutating `git notes` Annotations
```bash
# Automate binary search over commit history using a test script exit code
git bisect start HEAD v1.4.0
git bisect run pytest -q tests/test_regression.py
git bisect reset

# Attach post-merge audit metadata to a commit without rewriting its SHA
git notes add -m "Benchmark verified on staging cluster (p99=12ms)" HEAD
git log -n 3 --show-notes
```

### 30. Offline Bundle Archiving (`git bundle`) & Structured Ref Auditing (`git for-each-ref`)
```bash
# Package repository history into a single portable archive for air-gapped transfer or backup
git bundle create release-snapshot.bundle --all
git bundle verify release-snapshot.bundle
git clone release-snapshot.bundle restored-repo

# Query branches and tags sorted by committer date in machine-readable format
git for-each-ref --sort=-committerdate --format="%(refname:short) | %(objectname:short) | %(committerdate:short)" refs/heads refs/tags
```

