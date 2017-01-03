## Heroku - Django

1. Update Django model
 
 ```
$ heroku run python manage.py migrate
```

2. Reset database

 ```
$ heroku pg:reset DATABASE
$ heroku run python manage.py migrate --fake Django_Project_Name zero
```

3. Create **user** and **password**

 ```
$ heroku run python manage.py createsuperuser
```
