### Consult some git tutorials:
- Very simple: http://rogerdudler.github.io/git-guide/
- Interactive: https://learngitbranching.js.org/ or https://try.github.io/levels/1/challenges/1 or http://git.rocks/getting-started/
- Official doc: https://git-scm.com/docs
- Gui for windows (if you dont like command line): https://git-scm.com/download/gui/windows
- Some IDEs have integrated support for git, such as IntelliJ Idea, Eclipse, even Atom.io

---

Each issue should be worked on in a separate branches called "**i[number of issue]**".

Example: fixing issue **#21** would result in creating a new branch called **i21**

### Create new branch:

`git checkout -b i21`

This would also move all uncommited changes from the branch you are currently at.
```
# git status
On branch master
Your branch is up-to-date with 'origin/master'.

nothing to commit, working tree clean

# git checkout -b test
Switched to a new branch 'test'

... DO YOUR WORK - COMMIT CHANGES ... 
(as many as you like)
```

### Example commit:
```
# git add .
# git commit -m "change font color for h1"
```

### Example Push:
```
# git push
```

### rollback a github repository to a specific commit
```
# git reset --hard <old-commit-id>
# git push -f <remote-name> <branch-name>
```

When you think issue is ready, go to GitHub site and create a pull request, place the issue into **Review/QA pipeline**