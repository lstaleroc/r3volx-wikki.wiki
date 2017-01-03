## Deploy in heroku

1. Push changes to heroku master

 ```
 $ git push heroku master
```

2. Turn on a dyno
 
 ```
 $ heroku ps:scale web=1
```

3. Open the app in a browser

 ```
 $ heroku open
```

4. Turn off a dyno

 ```
 $ heroku ps:scale web=0
```

5. Show the log
 
 ```
$ heroku logs --tail
```

6. Configure environment variables
 ```
$ heroku config:add VARIABLE=VALUE
```

 or

 ```
$ heroku config:set VARIABLE=VALUE
```

7. Deploy from branch

 ```
$ git push heroku nombreBranch:master
```
