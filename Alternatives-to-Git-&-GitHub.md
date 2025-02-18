We explained [Git](https://github.com/bounswe/bounswe2025group2/wiki/Git-Research) & [GitHub](https://github.com/bounswe/bounswe2025group2/wiki/Introduction-to-GitHub) in their respective pages. I'll explain their alternatives in this page.

## 1. Git-based GitHub Alternatives

### 1.1. [GitLab](https://about.gitlab.com)
<img src="https://github.com/user-attachments/assets/23db9202-fb2a-4dea-83e8-0c5b546f4a9b" width="200" height="200">

Unlike GitHub, GitLab allows for self-hosting on top of cloud hosting. Which makes it a better fit for enterprises and security-focused teams. But it doesn't have the wide community that GitHub has. Because it utilizes self-hosting, it relies on heavier resources.

### 1.2. [Bitbucket](https://bitbucket.org)
<img src="https://github.com/user-attachments/assets/82fe0617-8271-4b51-aebd-4d62291c03c9" width="200" height="200">

Developed by Atlassian, used by teams that rely on their tools like [Jira](https://www.atlassian.com/software/jira). It supported both Git and Mercurial until 2020; now it only uses Git as the version control system. Until February of 2024, they supported Bitbucket servers, but as of now they no longer do. Now Bitbucket only supports cloud hosting like GitHub does. Their current biggest argument is Jira, which is better suited for agile development.

### 1.3. [Gogs](https://gogs.io)
<img src="https://github.com/user-attachments/assets/e3e8b023-68ac-4039-9061-472074e1d05e" width="200" height="200">

Gogs is a self-hosting version control management system. It's programmed in Go. Which makes it easier to run and install on various platforms. It has a minimal resource usage and low hardware requirement. This makes it a great fit for personal projects and small teams. It doesn't have built-in CI/CD support but _encourages_ external integrations. But it has a slow development and limited features. Yet, its minimality makes it a reasonable choice for some teams.

### 1.4. [Gitea](https://about.gitea.com)
<img src="https://github.com/user-attachments/assets/8e99616a-fd3b-42fc-9ce8-2e4dce33b60d" width="285" height="175">

Gitea is a fork of Gogs. Like Gogs, it focuses on self-hosting with minimal resource usage. It's mainly used by smaller teams. Its development is faster and has more features compared to Gogs. Its obvious advantages render Gitea the _spiritual_ successor of Gogs.

