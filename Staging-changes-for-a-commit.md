Use `git status` to compare the differences between your local branch and the remote github branch at a high level.

Use the `git add [file_names]` command to stage modified files, file deletions, and new files for a commit. This does not apply the changes to the remote branch and staged changes can be unstaged.

If there are files that are not getting added to the commit, or if you want an easier way of adding changes to a commit, use the `git add -i` command.

This command will prompt you will a menu that looks like:
```
$ git add -i
           staged     unstaged path
  1:    unchanged        +0/-1 TODO
  2:    unchanged        +1/-1 index.html
  3:    unchanged        +5/-1 lib/simplegit.rb

*** Commands ***
  1: [s]tatus     2: [u]pdate      3: [r]evert     4: [a]dd untracked
  5: [p]atch      6: [d]iff        7: [q]uit       8: [h]elp
What now>
```
Enter 'u', and enter the number of the file that you would like to add. A star will appear next to the files that have been added to the commit, like so:
```
Update>> 1,2
           staged     unstaged path
* 1:    unchanged        +0/-1 TODO
* 2:    unchanged        +1/-1 index.html
  3:    unchanged        +5/-1 lib/simplegit.rb
Update>>
```
After you are finished adding files, press enter to save your changes

To un-stage a file, press 'r' and follow the same steps as will staging.

For more info, read [git-scm's guide](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging).
