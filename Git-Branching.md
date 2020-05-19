# Getting Started

To get started with development clone the repository.

```
git clone git@github.com:Capstone-Team-C/IDD.git
cd IDD
```

You can use `git branch` to check that you are on the `develop` branch.

Use `git fetch` to retrieve the latest commits from the remote github repository. Unlike `git pull`, this will not try to merge any changes with your local repository.

# Creating a Feature Branch
To create a branch from the main `develop` branch:
```
git checkout develop
git branch feature/b1
git checkout feature/b1
```

# Curtis Branch Naming Recommendation
Per Curtis, a recommended naming convention that encapsulates JIRA issues is as follows:
```
`task/cjl/description/JIRA_TICKET_Number`  for a task
`bug/cjl/description/JIRA_TICKET_Number`  for a bug
`feature/cjl/description/JIRA_TICKET_Number`  for a story/feature
Where 'cjl' is the initials of the person working on the branch.
```

When the feature is ready to merge do a pull request and send a slack
message to David Post.

# Creating a dependent Feature Branch
If the next feature you want to work on does not depend on other unmerged
branches simply follow the steps from **Creating a Feature Branch**. This
way merging can go forward in a priority order.

If you have completed a feature and a pull request has not been merged
and the next feature is dependent upon work that you did on that branch
you can create a dependent feature branch.

To create a dependent feature branch:
```
git checkout feature/b1
git branch feature/b2
git checkout feature/b2
```

When this branch is ready to merge do a pull request and send a slack
message to David Post and note that it is dependent on another branch.