When you're ready to merge your code and open a pull request, follow these steps:

```
git pull (start with latest files)

git status (red = need to add files)
git add <filepath\filename> (or git commit -as to commit all files)
git status (if red, do above git add manually. New files must be git added)
git commit -s
git push
```

Now open the pull request on github. If there are any conflicts, follow these steps

```
git rebase origin/develop
git status (red = merge conflicts)
```

Resolve conflicts by editing the appropriate files in your preferred editor

```
git add <filepath\filename>  (and any other conflict files)
git rebase --continue
git log --oneline --graph (make sure it's a straight line)
git push --force 
```

Now go open the pull request on github