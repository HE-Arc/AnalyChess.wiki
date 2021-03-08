#Django

Step to use the project :
- install django ```pip install django```
- install mysqlclient ```pip install mysqlclient```
- create a mysql database ```create database analychess``` (in mysql terminal)
- modify the file settings.py database section and replace the Database dictionnary by

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'OPTIONS' : {
            'init_command': 'SET default_storage_engine=INNODB',
            'read_default_file': 'analychess/my.cnf',
        },
    }
}
```
- create a file my.cnf in analychess/analyches :
```
[client]
database = analychess
user = YourDBUsername
password = YourDBUserPassword
default-character-set = utf8
host = 127.0.0.1
port = 3306
```

- launch the server ```python manage.py runserver```
- if is said migration problems : CTRL + C and type ```python manage.py migrate```

# Django Rest + Debug toolbar
install the dependencies :
```
    pip install djangorestframework
    pip install django-debug-toolbar
```