# Managing Feature Branches

## Why Use Feature Branches?
Feature branches allow developers to work on new features without affecting the main codebase. This keeps the main branch stable and enables collaboration without conflicts.

## Creating a Feature Branch
```sh
git checkout -b feature-branch
```
Creates and switches to a new feature branch.

## Pushing the Feature Branch
```sh
git push origin feature-branch
```
Uploads the new branch to the remote repository.

## Working on the Feature Branch
After creating the branch, make changes, stage, and commit them as usual:
```sh
git add .
git commit -m "Implemented new feature"
```

## Keeping the Feature Branch Updated
To sync your feature branch with the main branch:
```sh
git checkout main
git pull origin main
git checkout feature-branch
git merge main
```
This prevents conflicts when merging later. Applying this step regularly (e.g., daily) when a feature addition takes significant time will reduce conflicts once the feature is complete. It helps stay up to date with the main branch.

## Merging the Feature Branch
Once the feature is complete, merge it into the main branch:
```sh
git checkout main
git merge feature-branch
```
Then delete the feature branch:
```sh
git branch -d feature-branch
```
**IMPORTANT:** We should always use pull requests instead of directly merging. The concept of pull requests is explained below.

## Handling Merge Conflicts
If there are conflicts during merging, Git will prompt you to resolve them manually. Open the affected files, fix conflicts, then:
```sh
git add <file>
git commit -m "Resolved merge conflicts"
```
By resolving the problems caused by version differences in those files, you can commit and push them without issues.

## Pull Requests

### What is a Pull Request?
A pull request (PR) is a feature of platforms like GitHub, GitLab, and Bitbucket that allows developers to propose changes to a repository. It provides a way to review, discuss, and approve code before merging it into the main branch.

### Creating a Pull Request
1. Push your feature branch to the remote repository:
   ```sh
   git push origin feature-branch
   ```
2. Navigate to your repository on GitHub (or another Git hosting service).
3. Click on **"Compare & pull request."**
4. Add a title and description explaining your changes.
5. Select the base branch (e.g., `main`) and the compare branch (e.g., `feature-branch`).
6. Click **"Create pull request."**

### Reviewing and Merging a Pull Request
1. Team members review the pull request and provide feedback.
2. If necessary, make changes and push them to the same feature branch.
3. Once approved, merge the pull request using the **"Merge"** button on the platform or:
   ```sh
   git checkout main
   git merge feature-branch
   ```
4. Delete the feature branch after merging:
   ```sh
   git branch -d feature-branch
   ```

### Why Use Pull Requests?
- **Code Review:** Ensures code quality and adherence to project standards.
- **Collaboration:** Encourages discussions and knowledge sharing.
- **Version Control:** Provides a clear history of changes and discussions.
- **Error Prevention:** Helps catch bugs before merging into the main branch.

Got it! Let’s continue with the **new parts of the article** focusing on **`git reset`**, **`git checkout`**, and **`git revert`**. These topics are crucial for understanding how to undo changes and navigate Git history effectively.

---

### Undoing Changes in Git

Git provides several tools to undo changes, depending on the situation. The most commonly used commands are **`git reset`**, **`git checkout`**, and **`git revert`**. Each serves a specific purpose, so it’s important to understand their differences.

---

### 1. **Git Reset**
`git reset` is used to undo changes by moving the **HEAD pointer** to a specific commit. It can modify the working directory, staging area, and commit history, depending on the mode used.

#### Modes of `git reset`:
- **`--soft`:** Moves the HEAD pointer to a specific commit but leaves the staging area and working directory unchanged. This is useful for redoing commits.
  ```bash
  git reset --soft <commit-hash>
  ```

- **`--mixed` (default):** Moves the HEAD pointer and resets the staging area to match the specified commit, but leaves the working directory unchanged. This is useful for unstaging changes.
  ```bash
  git reset --mixed <commit-hash>
  ```

- **`--hard`:** Moves the HEAD pointer, resets the staging area, and updates the working directory to match the specified commit. **This is destructive** and will permanently discard uncommitted changes.
  ```bash
  git reset --hard <commit-hash>
  ```

#### Common Use Cases:
- Undo the last commit (keep changes in the working directory):
  ```bash
  git reset --soft HEAD~1
  ```
- Unstage changes (keep changes in the working directory):
  ```bash
  git reset HEAD <file>
  ```
- Discard all changes and reset to a specific commit:
  ```bash
  git reset --hard <commit-hash>
  ```

---

### 2. **Git Checkout**
`git checkout` is used to switch branches or restore files from a specific commit. It does not modify the commit history but updates the working directory.

#### Switching Branches:
```bash
git checkout <branch-name>
```

#### Restoring Files:
- Restore a file from the last commit (discard changes in the working directory):
  ```bash
  git checkout -- <file>
  ```
- Restore a file from a specific commit:
  ```bash
  git checkout <commit-hash> -- <file>
  ```

#### Detached HEAD State:
If you check out a specific commit (instead of a branch), you enter a **detached HEAD state**. This allows you to explore the repository's history but is not intended for making changes.
```bash
git checkout <commit-hash>
```

---

### 3. **Git Revert**
`git revert` is used to **undo changes by creating a new commit** that reverses the effects of a previous commit. This is a safe way to undo changes because it does not rewrite history.

#### Reverting a Commit:
```bash
git revert <commit-hash>
```
This creates a new commit that undoes the changes introduced by the specified commit.

#### Reverting a Merge Commit:
If you need to revert a merge commit, you must specify the parent branch using the `-m` flag:
```bash
git revert -m 1 <merge-commit-hash>
```
Here, `-m 1` refers to the first parent branch (usually the main branch).

#### Common Use Cases:
- Undo a specific commit without rewriting history:
  ```bash
  git revert <commit-hash>
  ```
- Undo the last commit:
  ```bash
  git revert HEAD
  ```

---

### Comparison of `git reset`, `git checkout`, and `git revert`

| Command         | Purpose                                                                 | Effect on History          | Safe for Shared Repositories? |
|-----------------|-------------------------------------------------------------------------|----------------------------|-------------------------------|
| **`git reset`** | Moves the HEAD pointer to a specific commit (can discard changes).      | Rewrites history           | No (use with caution).        |
| **`git checkout`** | Switches branches or restores files from a commit.                   | Does not modify history    | Yes.                          |
| **`git revert`** | Creates a new commit that undoes the changes of a previous commit.   | Preserves history          | Yes.                          |

---

### When to Use Each Command:
- Use **`git reset`** to undo local changes or rewrite commit history (only for private branches).
- Use **`git checkout`** to switch branches or restore files without modifying history.
- Use **`git revert`** to undo changes in a shared repository without rewriting history.

---

### Example Workflow

1. **Undo the last commit (keep changes):**
   ```bash
   git reset --soft HEAD~1
   ```

2. **Discard changes in a file:**
   ```bash
   git checkout -- <file>
   ```

3. **Revert a specific commit:**
   ```bash
   git revert <commit-hash>
   ```

4. **Reset to a previous commit (discard all changes):**
   ```bash
   git reset --hard <commit-hash>
   ```

---

### Conclusion

Understanding **`git reset`**, **`git checkout`**, and **`git revert`** is essential for managing changes and navigating Git history effectively. Each command has a specific use case, so choose the one that best fits your needs:
- Use **`git reset`** for local changes and history rewriting.
- Use **`git checkout`** for switching branches or restoring files.
- Use **`git revert`** for undoing changes in shared repositories.
