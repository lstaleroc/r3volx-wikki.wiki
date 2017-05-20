##  Commit and Push new app

1. Create new local repository

 ```
$ git init
```

2. Add changes to repository

 ```
$ git add .
```

3. Commit changes
 
 ```
$ git commit -m 'initial commit’
```

4. Add remote url repo to **origin**

 ```
$ git remote add origin git_remote_url
```

5. Pull from remote repository to synchronize local and remote

 ```
$ git pull origin master
```

6. Push changes to remote repository

 ```
$ git push origin master
```
##  Create repository from command line
 ```
$ echo "# asdasdasasd" >> README.md
$ git init
$ git add README.md
$ git commit -m "first commit"
$ git remote add origin git@github.com:lstaleroc/repo-name.git
$ git push -u origin master
```
