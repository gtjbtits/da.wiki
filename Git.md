# Git flow
We are try to using [GitHub flow](https://guides.github.com/introduction/flow/) so:
* Anything in the *master* branch is **always deployable**

## Branch attributes
* Each branch name (except */hotfix*) **must starts with task Id**: `PLVAS-501-testcontainers-nexus-ci` or just `PLVAS-501`
* You could create linked branch by your own or with the help of [Jira](https://confluence.atlassian.com/bitbucketserver/branches-776639968.html). We are using *Custom* branch type - **no prefixes**.
* Only **hotfix/something** branches are allowed without the task link. Trey must contain only **few changes and strong explanation** why they're was made

## Commit message attributes
* Each commit is considered a **separate unit of change**
* Each commit has an commit message explaining **why** a particular change was made
* Each commit **must starts with task Id and must contains description**: `PLVAS-501 Перенос контейнеров на Nexus ВТБ для проверки CI на BitBucket`
* Remember - **only Russian**

## Pull request attributes
* Each pull request **must starts with task Id and must contains description**:  `PLVAS-501 Настроить TestContainers на Nexus CI в ВТБ`

# Before PR checklist
* Check you code by [SonarLint](https://plugins.jetbrains.com/plugin/7973-sonarlint) plugin. We are using default settings
* [Optimize imports](https://github.com/gtjbtits/da/wiki/Idea-Settings#%D0%9A%D0%B0%D0%BA-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-optimize-imports-%D1%82%D0%B0%D0%BA-%D1%87%D1%82%D0%BE%D0%B1%D1%8B-%D0%BD%D0%B5-%D0%B1%D1%8B%D0%BB%D0%BE-) <details><summary>How to do it automatically on commit?</summary>![Idea Optimize imports](https://github.com/gtjbtits/da/raw/master/static/idea_optimize_imports.png)</details>
* Run tests
