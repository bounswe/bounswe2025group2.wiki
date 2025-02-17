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
