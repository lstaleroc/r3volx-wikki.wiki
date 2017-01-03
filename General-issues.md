## General issues python - Django

1. Mysql

 **Issue**

 _When executing:_

 ```
$ python manage.py migrate
```

 _Error → django.core.exceptions.ImproperlyConfigured: Error loading MySQLdb module: No module named 'MySQLdb'_

 **Solution**

 ```
$ pip install mysqlclient
```
