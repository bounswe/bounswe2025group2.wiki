We will share two useful repositories that use GitHub well in our opinion.

# 🛠️ Utilizing Git & GitHub: Best Practices from the VS Code Repository

## 🔍 Introduction
The [VS Code GitHub repository](https://github.com/microsoft/vscode) serves as an exemplary model of structured GitHub usage. This guide highlights essential best practices in repository management, branching strategies, issue tracking, pull request workflows, and continuous integration/continuous deployment (CI/CD) automation.

## 📁 Repository Structure
- **🌱 Main Branch (`main`)**: The primary branch where stable updates are merged.
- **🚀 Feature Branches**: Dedicated branches for developing new features and bug fixes before integration.
- **📦 Release Branches (`release/x.x`)**: Version-specific branches used for stable software releases.
- **🧪 Experimental Branches**: Temporary branches used for testing and evaluating new concepts before potential inclusion.

## 🤝 Contribution Workflow
### 🍴 Forking & 📥 Cloning
To contribute, developers should fork the repository and clone it locally:
```sh
# Clone the repository
$ git clone https://github.com/microsoft/vscode.git
$ cd vscode
```

### ✨ Creating a Feature Branch
New contributions should be developed on a separate branch:
```sh
# Create and switch to a new feature branch
$ git checkout -b feature-branch-name
```

### 📝 Committing Changes
Commits should follow a structured format to ensure clarity:
```sh
$ git commit -m "feat: Add new sidebar component"
```

### 📤 Pushing & Submitting a Pull Request
```sh
# Push the feature branch to the forked repository
$ git push origin feature-branch-name
```
Then, open a pull request (PR) on GitHub, ensuring it adheres to the repository’s PR template.

## 🐞 Issue Tracking
VS Code employs a well-defined labeling system to categorize issues effectively:
- **`🐛 bug`** - Denotes a reported defect in the codebase.
- **`✨ feature-request`** - Suggests a new feature for consideration.
- **`🆕 good first issue`** - Identifies beginner-friendly contributions.
- **`❓ needs more info`** - Requests additional details before proceeding.

Issue submissions must follow a structured template to maintain consistency.

## 🔄 Pull Request Lifecycle
- All PRs should be linked to a relevant issue when applicable.
- Draft PRs are recommended for ongoing, unfinished work.
- Maintainers conduct thorough reviews before merging changes.
- CI checks (e.g., linting and unit tests) must pass before approval.

## ⚙️ CI/CD Pipeline
VS Code leverages **GitHub Actions** to automate various aspects of the development process:
- Automated test suites are triggered on every pull request.
- Linting tools ensure code quality standards are maintained.
- Nightly builds are deployed for early-stage testing.

## 🎯 Conclusion
The VS Code repository exemplifies structured and efficient GitHub management. By adhering to its best practices—well-defined branching strategies, systematic issue tracking, and automated CI/CD workflows—development teams can enhance collaboration and maintain a high-quality codebase.

