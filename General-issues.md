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

2. Postrgres

 **Issue**

 _When executing (in virtualenv):_

 _Error →     ld: library not found for -lssl
    clang: error: linker command failed with exit code 1 (use -v to see invocation)
    error: command '/usr/bin/clang' failed with exit status 1_

 **Solution**

 Check psycopg2 global installation (outside env)

 ```
$ pip3 install psycopg2
```

 If installation is ok:

 ```
$ xcode-select --install
```