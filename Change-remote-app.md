## Change remote app

1. Remove current remote app
 
 ```
 $ git remote rm heroku
```

2. Set new app
 
 ```
 $ heroku git:remote -a 'appname'
```

3. Check new remote app
 
 ```
$ heroku apps:info
```
