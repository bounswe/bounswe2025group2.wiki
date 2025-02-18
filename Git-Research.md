# Introduction to Git

## What is Git?

Git is a distributed version control system (VCS) used to track changes in code during software development. It allows multiple developers to collaborate efficiently while maintaining a history of changes.

### Key Features of Git:
- **Distributed System:** Every developer has a complete copy of the repository.
- **Branching and Merging:** Enables parallel development through branches.
- **Lightweight and Fast:** Efficient performance even with large projects.
- **Collaboration:** Allows multiple contributors to work simultaneously.
- **History and Tracking:** Maintains a detailed record of changes.

## Installing Git

Git can be installed from [git-scm.com](https://git-scm.com/downloads) for Windows, macOS, and Linux.

### Verify Installation
```sh
git --version
```
If installed correctly, this command will display the Git version.

## Configuring Git

Before using Git, set up your username and email:
```sh
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```
To check your configuration:
```sh
git config --list
```

## Basic Git Commands

### Initializing a Repository
```sh
git init
```
Creates a new Git repository in the current directory.

### Cloning a Repository
```sh
git clone <repository-url>
```
Creates a local copy of a remote repository.

### Checking Repository Status
```sh
git status
```
Shows the status of changes in the working directory.

### Adding Changes to Staging
```sh
git add <file>
```
Stages a file for commit.

To stage all changes:
```sh
git add .
```

### Committing Changes
```sh
git commit -m "Commit message"
```
Saves the staged changes to the repository with a descriptive message.

### Pushing Changes to Remote Repository
```sh
git push origin <branch-name>
```
Uploads commits to a remote repository.

### Pulling Latest Changes from Remote Repository
```sh
git pull origin <branch-name>
```
Fetches and merges changes from a remote repository.

### Creating a Branch
```sh
git branch <new-branch>
```
Creates a new branch.

### Switching Branches
```sh
git checkout <branch-name>
```
Switches to another branch.

Alternatively, using the newer command:
```sh
git switch <branch-name>
```

### Merging Branches
```sh
git merge <branch-name>
```
Merges changes from another branch into the current branch. The specified branch name is the branch from which changes are taken.

Example:
```sh
git merge feature-branch
```
This merges `feature-branch` into the current branch.

If conflicts occur, resolve them manually, then commit the merge:
```sh
git add .
git commit -m "Resolved merge conflicts"
```

### Rebasing Branches
```sh
git rebase <branch-name>
```
Moves the current branch’s commits on top of the specified branch, creating a linear history.

Example:
```sh
git checkout feature-branch
git rebase main
```
This applies all `feature-branch` changes on top of `main`.

To resolve conflicts during a rebase:
1. Edit conflicted files.
2. Stage the resolved files:
   ```sh
   git add .
   ```
3. Continue the rebase:
   ```sh
   git rebase --continue
   ```

To abort a rebase:
```sh
git rebase --abort
```

### Viewing Commit History
```sh
git log
```
Displays a history of commits.

### Undoing Changes
- **Undo unstaged changes:**
  ```sh
  git checkout -- <file>
  ```
- **Undo staged changes:**
  ```sh
  git reset HEAD <file>
  ```
- **Undo the last commit:**
  ```sh
  git reset --soft HEAD~1
  ```

### Stashing Changes
If you need to switch branches but have uncommitted changes:
```sh
git stash
```
This temporarily saves changes without committing them.

To reapply stashed changes:
```sh
git stash pop
```

## Conclusion

Git is a powerful tool for version control, enabling efficient collaboration and code management. By mastering these basic commands, you can effectively track, share, and manage your code changes.