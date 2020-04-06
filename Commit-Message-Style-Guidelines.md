A commit message does many things. The first line is a succinct
summary of what the commit fixes. The body should explain what
it does. And the footer should list who committed this and
possibly any coauthors. An outline of a commit looks like this:

```
Summary

What you did. Considerations made, something useful or
known issue about the commit.

Signed-off-by: Author <email@example.com>
```

# Summary

The summary is useful when viewing a commit tree. It is what shows
up in Github next to each file with the last commit that changed 
the file. It can be viewed easily on the command line with

```
git log --oneline
```

Which displays the commit hash and the first summary line.

This summary should be succinct and begin with a past tense
verb. For example:

`Added new widget to home page`

# The Body 

In git parlance a paragraph ends when there is a blank line,
not necessarily when there is a new line or carriage return.
For instance:

```
This is
all
one
paragraph as far as
git is concerned.
```

And:

```
This is a very short paragraph.

This is a new paragraph.
```

The body of the message can include an overview of what
was changed and how. One may also include any special
considerations or shortcomings in this portion. The body
of the message can be any number of paragraphs.

# The Signature
The signature can be automatically generated when creating
a commit by using the following command:

```
git commit -s
```

This will add the `Signed-off-by: Author <email@example.com>`
to the last line of the commit message. Some unofficial uses
include adding in co-authors as `Coauthored-by: Coauthor <email2@example.com>`.

This gives a good view of who has authored what code and who
has also helped author what code. The standard git commit does
store the information of the author as a field and is independent
of whatever the commit message itself says but has no ability to
attribute to a second author, hence the unofficial use of
Coauthor.

# Feature Merges

As a manner of style we would like to keep merging down to
a minimal number of commits in the branch. This can be easily
done by using `git rebase -i HEAD~<number of commits>` and
choosing which commits to squash up to the previous commit.
To count the number of commits in the branch, use `git log`.
The interface will give an option to edit the commit message
and the above guidelines should be followed.

TIP: Use a search and replace with confirmation to quickly 
replace 'pick' with 'squash' by running `:%s/pick/squash/gc`
and hitting 'y' for yes to replacing for every pick until the
previous/latest commit you want to pick.

A typical workflow may have many small commits while working
through a problem, but the final solution can be summed up
generally in a single commit. A guideline should be that
a commit adds or fixes a single feature and should be able
to be cherry-picked, which is the process of taking a single
commit from a branch and applying it to another. You should
not need to pick multiple commits to have a single feature
work. This way we can more easily root cause a regression
down to a single commit rather than a set of commits.

