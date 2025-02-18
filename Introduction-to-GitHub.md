# Introduction to GitHub

<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" alt="GitHub Logo" width="150">


## What is GitHub?
GitHub is a cloud-based platform that facilitates version control and collaborative software development. It is built on **Git**, an open-source version control system that allows multiple developers to track and manage changes in their codebase. GitHub enhances Git by providing an intuitive web interface, powerful collaboration tools, and integrations with various development workflows.

## History and Origin
GitHub was founded in **2008** by **Tom Preston-Werner, Chris Wanstrath, Scott Chacon, and P. J. Hyett** as a way to simplify code sharing and collaboration using Git. Before GitHub, developers had to rely on complex command-line operations or self-hosted repositories to manage projects.

### Key Milestones:
- **2008** - GitHub was launched.
- **2010** - GitHub reached 1 million repositories.
- **2018** - Microsoft acquired GitHub for **$7.5 billion**.
- **2020** - GitHub introduced **GitHub Codespaces**, a cloud-based development environment.
- **2023** - GitHub Copilot, an AI-powered coding assistant, became widely available.

## Aim of GitHub
GitHub aims to provide a **seamless and efficient platform for developers** to:
- Host and manage code repositories.
- Track and review changes using **pull requests and issues**.
- Facilitate open-source contributions.
- Automate software development workflows using **GitHub Actions**.
- Enhance collaboration among developers worldwide.


## Why Use GitHub?
GitHub is widely used for:
- **Open-source projects** (e.g., [[Linux](https://github.com/torvalds/linux)](https://github.com/torvalds/linux), [[TensorFlow](https://github.com/tensorflow/tensorflow)](https://github.com/tensorflow/tensorflow), [[React](https://github.com/facebook/react)](https://github.com/facebook/react)).
- **Enterprise software development** with private repositories.
- **Collaborative coding** among teams worldwide.
- **Learning and showcasing projects** with an online portfolio.

## Conclusion
GitHub has revolutionized software development by making version control and collaboration more accessible. Whether for individual projects, team collaboration, or large-scale enterprise development, GitHub remains a vital tool for developers and organizations worldwide.

🚀 **Start exploring GitHub today!** [[Sign up here](https://github.com/)](https://github.com/)

# Repo Tabs
### Code


### Issues


### Pull Requests 


### Discussions


### Actions
the ***GitHub Actions*** is a powerful automation tool that lets you define workflows for various tasks in your repository, i lets you write YAML files to automatically perform tasks on your repository, whenever some specified set of events happen, the tasks you can perform include:
* Automated Code testing
* Auto Deployment of you code to some given instance
* Code Formatting and Linting
* Automatic release management

an example YAML file for automated testing would look like: 

```
name: Run Python Tests # name of workflow
on: [push, pull_request] # specified events that'll trigger this workflow

jobs:
  test:
    runs-on: ubuntu-latest
    steps: # steps to perform this workflow
      - name: Checkout code #checkout code
        uses: actions/checkout@v3

      - name: Set up Python # set up python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies # install dependencies
        run: |
          pip install -r requirements.txt

      - name: Run tests # run tests
        run: pytest
```

### Projects


### Wiki
the ***GitHub Wiki*** is a built-in documentation system that allows users to create structured documentations for their repositories
, unlike the Readme.md files under the main code part of the repository, the wiki pages are kept under a seperate Git repository
the main supported file format in Wiki is markdown, (.md) but you can also embed elements inside of it such as HTML or use directly txt, XML etc. instead (they won't be rendered by GitHub, but you can still upload these). the main use cases for GitHub wiki include:
* Project Documentation
* API Documentation
* Release Notes & Changelogs
* Usage Guidelines & Best Practices

with that being said the GitHub wiki can also be used for other purposes as well, such as creating Open Source Contribution Guides, or to create an internal knowledge base for software teams etc.

### Security 
the GitHub security is a tool provide some ways to save the repository from security vulnerabilities, these include:
* ***static analysis***: Automatically scans your code for security vulnerabilities and coding errors.
* ***secret scanning***: Detects hardcoded API keys, passwords, and tokens in your repository.  
* ***Dependency Graph & Vulnerability Alerts***: Monitors project dependencies for security vulnerabilities.
* ***Dependabot***: Keeps dependencies up to date by opening automatic pull requests for security patches.

it aims to provide security for users' and maintainers' critical informations that rely on security of the code 

### Insights


### Settings 
The GitHub settings provides some basic options & settings, from this tab, you can change
* whether the repo is private or public
* whether ceratin git operations (force push for example) are allowed in this repository 
