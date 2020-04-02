# What is Pruning?

Pruning refers to the removal of branches that are no longer neccessary. This
may be from branches that were testing out concepts that are now abandoned or
more commonly from branches that have now been merged and are no longer needed.

# How to Prune

## Pruning on Github
To prune on Github go to the `<>Code` tab and click on `branches` where it will
show a list of branches you have created and a list of all branches. Ones that
have been merged should be deleted.

## Pruning locally
When branches are deleted from Github this does not effect your local copy of the
respository. This can be good for in case you deleted a branch remotely that should
not have been deleted, you can push the branch again to Github to restore it. But
it also ends up cluttering your local repository. To prune locally do the following

```
git remote prune origin --dry-run
```

This will produce a list of branches that would be pruned. If you are happy with this
list then run the command again without `--dry-run`.

```
git remote prune origin
```

This deletes the references to the remote branch that are no longer there.

## Removing Remotely Deleted Branches After Pruning

We have now removed branches and their links to the remote that no longer exist
but the branch still exists locally. To remove these branches we will need to
use the `git branch -D` command.

```
git branch -vv
```

This will list the branches you have and a column of their status, such as behind,
or gone, after the branch name. If no other is listed then it is caught up with
remote. You may wish to delete the branches that have their status listed as gone.

```
git branch - D my_feature_branch
```

This deletes the branch locally. This does not delete the branch on Github. If we have
already pruned the references for the branches that no longer exist then this deletes
our local copy as well.