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

When you think issue is ready, go to GitHub site and create a pull request, place the issue into **Review/QA pipeline**