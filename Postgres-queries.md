1. Point to postgres app
  
 ```
$ which psql
```

1. Start postgres command line
  
 ```
$ psql -h localhost
```

1. Create database

 ```
=# CREATE DATABASE db;
```

1. Create user and privileges

 ```
  =# CREATE ROLE myusername WITH LOGIN PASSWORD 'mypassword';
  =# GRANT ALL PRIVILEGES ON DATABASE db TO myusername;
  =# ALTER USER myusername CREATEDB;
```

1. List all databases

 ```
=# \l
```

1. Delete database

 ```
=# DROP DATABASE db;
```

1. Quit postgres console

 ```
=# \q
```
