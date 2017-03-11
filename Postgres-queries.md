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

1. Delete database

 ```
=# DROP DATABASE db;
```
