## Django configuration

1. **Install Django framework from the official site [official link](https://www.djangoproject.com/)**

 _Check Django version after installation_

 ```
$ python -m django --version
```

2. **Create new Project**

 ```
$ django-admin startproject “projectName”
```

 **Virtual environment:**

 ```
$ virtualenv env
$ source env/bin/activate
(env) $ deactivate
```

3. **Configure DB connection**

  In the file _setting.py_

  Example for mysql:
  _Mysql Database “galeria” must exists._

 ```
  DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'galeria',
        'USER': 'root',
        'PASSWORD': 'mysql',
        'HOST': '127.0.0.1',
       'PORT': '3307'
     }
   }
```
 
 ```
 $ python manage.py migrate
```

 or

 ```
 $ python manage.py migrate --settings=Project.settings.settings_file
```

4. **Run application**

 ```
$ python manage.py runserver
```

  Check http://localhost:8000/

  **_To change default port (8000)_**

 ```
$ python manage.py runserver 9000
```

  Check http://localhost:9000/

  **_Run with specified settings_**

 ```
  $ python manage.py runserver --settings=Project.settings.settings_file
```

5. **Migrations**

  When the model is updated is necessary to tell django to update the model.

 ```
$ python manage.py makemigrations appNameToUpdate
```

 or

 ```
$ python manage.py makemigrations appNameToUpdate --settings=Project.settings.settings_file
```

  It creates a number of migration file with an identifier
  **ie:** polls/migrations/0001_initial.py:

 ```
$ python manage.py sqlmigrate polls ‘0001’
```

6. **Super User**

 ```
$ python manage.py createsuperuser
```

 _Enter username, email and password_

7. **Update and install enviroment packages**

 ```
$ pip install -r requirements.txt
```

8. **Add all project dependencies to requirements.txt**

 ```
$ pip freeze > requirements.txt
```
