[Github Jira Integration](https://github.com/integrations/jira)

We're trying to piece together these legos. We want each piece to work bidirectionally. For now, until we get Azure going we want to lock down our `master` branch and allow commits to be going into feature branches. We don't really want to start checking commit messages until we get the pipeline going so we can check that things build correctly.

[Github for Jira](https://marketplace.atlassian.com/apps/1219592/github-for-jira?hosting=cloud&tab=overview)
is the Jira Cloud Marketplace App for integration and using [Smart Commits](https://confluence.atlassian.com/fisheye/using-smart-commits-960155400.html) to handle workflow.

To enable Smart Commits follow [Enable Smart Commits](https://confluence.atlassian.com/adminjiracloud/enable-smart-commits-776830276.html) found on the Atlassian site.

We're not sure if we'll use Smart Commits. This sort of depends on how nicely they play with the actual commit message. More for later sections.

# More on Smart Commits
[Big Brass Band - Smart Commits](https://bigbrassband.com/git-integration-for-jira/documentation/smart-commits.html)

Sadly we had to go to a third party to actually get any up to date information on this. Still looking for actual documentation on the feature.

# TO-DO
See if there is a way to use commit-hooks to enforce ticket numbers in commit messages. I would rather have commit requirements like that in Github.