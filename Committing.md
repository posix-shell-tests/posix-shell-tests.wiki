## Merges

When merging a pull request, it is necessary to merge into trunk; i.e., the *master* branch. There are several merge types possible: a normal merge, a merge with rebase, or a squash merge. All of them produce the same code changes, but show different history in the repo. This is important for identifying which commits caused a regression, or why a particular line of code exists. A summary of the differences is:

1. A normal merge will show that the code diverged into separate branches, and then later reunited. This is the "true" history, but may be confusing.
2. A merge with rebase will show that the changes were all made on the tip of the trunk, so nothing ever diverged. This is a somewhat falsified history, but it keeps the history linear and understandable.
3. A squash merge throws away the entire history of the branch, resulting in a single commit.

For more information refer to a book like [Pro Git](http://git-scm.com/book) or [Version Control With Git](http://shop.oreilly.com/product/0636920022862.do). The former is free online but the latter is the better book on the topic of using Git.

The merge guidance is:

1. Do a rebase for most branches or pull requests, if they are simple - contain only a few commits and touches only a few files. Here is an example:

    >     git checkout -b SomeBody-improvement master
    >     git pull git://github.com/SomeBody/posix-shell-tests.git improvement
    >     git rebase master
    >     git checkout master
    >     git merge SomeBody-improvement
    >     git pull --rebase ; git push origin master

2. If the branch or pull request contains a lot of important history you should do a regular merge. For example, a large feature was developed incrementally, and most revisions are testable. Then it can be useful to preserve true history, so we can track down exactly when a regression occurred (e.g. with `git bisect`). In that case, do a regular merge. The steps are the same as for a rebase, except omit the `git rebase master` line.

3. If the branch or pull request contains a lot of unimportant history - "thrashing around" - then do a squash merge:

    >     git checkout -b SomeBody-improvement master
    >     git pull git://github.com/SomeBody/posix-shell-tests.git improvement
    >     git checkout master
    >     git merge --squash SomeBody-improvement
    >     [Add a commit message explaining what you did]
    >     git pull --rebase ; git push

4. Alternatively, `git rebase --interactive` can also squash commits, but will keep attribution

    >     git checkout -b SomeBody-improvement master
    >     git pull git://github.com/SomeBody/posix-shell-tests.git improvement
    >     git rebase --interactive master
    >     [Edit according to the instructions]
    >     git checkout master
    >     git merge SomeBody-improvement
    >     [This should now be a fast-forward which does not create a merge-commit]
    >     git pull --rebase ; git push