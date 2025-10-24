# Git Workflow Conventions

This page outlines the team’s conventions for working with Git — including branching, merging, pull requests, commits, and general best practices.  
Our goal is to maintain a clean, traceable, and collaborative version control workflow.

---

## 1. Branching

- Branches start from the `main` branch.  
- There are no fixed prefixes; each member names branches according to the task or functionality.  
- Issue numbers are not used in branch names, but PRs must be linked with corresponding issues.  
- Branches are deleted immediately after merging to prevent repository bloating.

---

## 2. Merging and Pull Requests (PRs)

- PRs are required for all changes; no direct pushes to `main`.  
- Force pushing to `main` is strictly forbidden, except in urgent situations approved by team leads (Berkay or Güney).  
- Merge commits are used; no squash or rebase merges.  
- PRs must be reviewed by assigned reviewers, but everyone is encouraged to give feedback.  
- There is no strict format for PR titles or descriptions, but they should clearly summarize the purpose of the change.

**PR Guidelines**
- Ensure your branch is up to date with `main` before creating a PR.  
- Provide a clear description of what’s changed and why.  
- Link the relevant issue to the PR.  
- Wait for review and approval before merging.  

---

## 3. Commit Conventions

- No strict commit message format is required.  
- Messages should be concise yet descriptive.  
- There are no length limits or body text requirements, but clarity is preferred.  
- Commits are not signed and do not need issue references.  

---

## 4. General Best Practices

- Commit regularly to maintain clear progress tracking and make rollback easier.  
- Always pull the latest `main` before opening a PR to reduce merge conflicts.  
- Push only when the build is successful and the code is functional.  
- Do not push known bugs unless the team explicitly decides to address them later.  
- The project uses an automated CI/CD pipeline that runs build checks on every commit — only push when these checks pass.  
- Never push unreviewed code to shared branches.  

---

## ✅ Acceptance Criteria

- The wiki documents branching, merging, and PR conventions.  
- Commit message and general Git usage guidelines are included.
