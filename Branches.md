## Branches

1. Create new local **branch**

 ```
$ git checkout -b branch
```

2. Check the status of the new branch
 ```
$ git status
```

3. Add changes to the new branch

 ```
$ git add .
```

4. Commit changes

 ```
$ git commit -m 'comentario'
```

5. Push changes to remote repository _(this will create the new branch)_

 ```
$ git push origin branch
```

6. Switch between branches
 
 ```
$ git checkout branch_to_switch
```

7. Delete local branch

 ```
$ git branch -d branch_to_delete
```

8. Delete remote branch

 ```
$ git push origin --delete branch_to_delete
```

9. Rename current local branch

 ```
$ git branch -m <newname>
```

10. Merge a branch

 ```
$ git merge branch_to_merge
```
 _This will merge **branch_to_merge** into the current branch._

11. Fetch a branch

 ```
$ git fetch
```

 _This will update the local repository with the new branches created in the remote_

12. Assume unchanged file

 ```
$ git update-index --assume-unchanged pathUnderRootFolder/file
```
