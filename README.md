# Git Worktree Demo Repository

This repository is used to demonstrate the concept of `git worktree`.

## How the Worktrees Were Created

To demonstrate `git worktree` with two branches, we ran the following commands from the repository root:

1. **Initial Commit** (worktrees require an existing commit history):
   ```powershell
   git add README.md
   git commit -m "Initial commit"
   ```

2. **Create Worktree for Feature Alpha**:
   ```powershell
   git worktree add ../git-worktree-alpha -b feature-alpha
   ```

3. **Create Worktree for Feature Beta**:
   ```powershell
   git worktree add ../git-worktree-beta -b feature-beta
   ```

4. **Verify Worktrees**:
   ```powershell
   git worktree list
   ```

## How to Remove Worktrees

When you are done working on a branch and want to clean up the worktree, you can remove it:

1. **Remove a Worktree**:
   ```powershell
   git worktree remove ../git-worktree-alpha
   ```
   *This deletes the folder and cleans up Git's internal tracking references.*

2. **Force Remove (with uncommitted changes)**:
   ```powershell
   git worktree remove -f ../git-worktree-alpha
   ```

3. **Prune Dead Worktrees**:
   If you manually deleted a worktree directory (e.g., via File Explorer) instead of using `git worktree remove`, clean up the stale references in Git using:
   ```powershell
   git worktree prune
   ```
