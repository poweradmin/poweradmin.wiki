### Cherry pick commits from clone
```
git remote add USERNAME git://github.com/USERNAME/poweradmin.git
git fetch USERNAME
git cherry-pick COMMIT_ID
git add file
git commit -a
git push
```

###  Revert merge changes
```
git reset --hard HEAD
```