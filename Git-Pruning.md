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

This makes the branches that were deleted remotely be deleted locally also.

## Advanced Pruning

If you would like to only remove certain branches locally you can do so with
the `git branch -D` command.

```
git branch
```

This will first list the branches that you have.

```
git branch - D my_feature_branch
```

This deletes the branch locally. This does not delete the branch on Github