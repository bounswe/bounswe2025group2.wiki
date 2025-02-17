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
Merges changes from another branch into the current branch. It should be noted that the specified branch name is the branch which we take the changes from.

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

## Managing Feature Branches

### Why Use Feature Branches?
Feature branches allow developers to work on new features without affecting the main codebase. This keeps the main branch stable and enables collaboration without conflicts.

### Creating a Feature Branch
```sh
git checkout -b feature-branch
```
Creates and switches to a new feature branch.

### Pushing the Feature Branch
```sh
git push origin feature-branch
```
Uploads the new branch to the remote repository.

### Working on the Feature Branch
After creating the branch, make changes, stage, and commit them as usual:
```sh
git add .
git commit -m "Implemented new feature"
```

### Keeping the Feature Branch Updated
To sync your feature branch with the main branch:
```sh
git checkout main
git pull origin main
git checkout feature-branch
git merge main
```
This prevents conflicts when merging later. So, applying this step regularly (for example every day) when a feature addition takes a significant time will allow us to have less conflicts once we are done with the feature. It is basically used to stay up to date with the main branch.

### Merging the Feature Branch
Once the feature is complete, merge it into the main branch:
```sh
git checkout main
git merge feature-branch
```
Then delete the feature branch:
```sh
git branch -d feature-branch
```

#### ***IMPORTANT***: We should always use **pull requests** instead of directly merging. The concept of pull requests is mentioned below.

### Handling Merge Conflicts
If there are conflicts during merging, Git will prompt you to resolve them manually. Open the affected files, fix conflicts, then:
```sh
git add <file>
git commit -m "Resolved merge conflicts"
```
By resolving the problems caused by the version difference between those files, you are not able commit and push them without a problem.


## Pull Requests

### What is a Pull Request?
A pull request (PR) is a feature of platforms like GitHub, GitLab, and Bitbucket that allows developers to propose changes to a repository. It provides a way to review, discuss, and approve code before merging it into the main branch.

### Creating a Pull Request
1. Push your feature branch to the remote repository:
   ```sh
   git push origin feature-branch
   ```
2. Navigate to your repository on GitHub (or another Git hosting service).
3. Click on "Compare & pull request."
4. Add a title and description explaining your changes.
5. Select the base branch (e.g., `main`) and the compare branch (e.g., `feature-branch`).
6. Click "Create pull request."

### Reviewing and Merging a Pull Request
1. Team members review the pull request and provide feedback.
2. If necessary, make changes and push them to the same feature branch.
3. Once approved, merge the pull request using the "Merge" button on the platform or:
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



## Conclusion

Git is a powerful tool for version control, enabling efficient collaboration and code management. By mastering these basic commands, you can effectively track, share, and manage your code changes.
