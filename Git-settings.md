## User and email

1. Check for current username and email

 **Current username:**

 ```
$ git config user.name
```

 **Current email:**

 ```
$ git config user.email
```

2. Set new username and email

 **Set username:**

 ```
$ git config user.name new_user_name
```

  **Set email:**
 ```
$ git config user.email new_email@domain.com
```

  **Adding _--global_ sets to the global config**

3. Clear credentials in **OSX KeyChain** (Mac)

 ```
$ git credential-osxkeychain erase
```

4. Show current remote

 ```
$ git remote -v
```

5. Set new remote

 ```
$ git remote set-url origin "new remote url" 
```
