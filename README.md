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
