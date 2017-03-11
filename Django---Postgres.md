## Django - postgres

1. Install postgres

 ```
$ brew install postgresql
```

2. Start postgres service

 ```
$ brew services start postgresql
```

3. Stop postgres service

 ```
$ brew services stop postgresql
```

4. Restart postgres service

 ```
$ brew services restart postgresql
```

5. Configure database

  1. Point to postgres app
  
    ```
  $ which psql
  ```

  2. Start postgres command line
  
    ```
  $ psql -h localhost
  ```
  
  3. If this command rises an error like psql: FATAL: password authentication falied for user “username”, and you’re sure you have entered your password correctly, you have to enter psql using the postgres user
  
    ```
  $ sudo -u postgres psql
  ```
  
  4. On the other hand, if you get an error like psql: FATAL: database <user> does not exist, it might be because your package manager failed to create the proper database, see this post for more info. To solve this problem, try
  
    ```
  $ createdb
  $ psql -h localhost
  (or $ sudo -u postgres psql)
  ```

  5. Now, you should be in the command line of Postgres. You can exit this environment by typing
  
    ```
  \q
  ```
  
    to list all databases
  
    ```
  \l
  ```
  
  6. Next, we will create a new database for our project and a new user to whom you will give access to the database
  
    ```
  $ CREATE DATABASE taskbuster_db;
  (or $ sudo -u postgres createdb taskbuster_db)
  $ psql
  (or $ sudo -u postgres psql)
  CREATE ROLE myusername WITH LOGIN PASSWORD 'mypassword';
  GRANT ALL PRIVILEGES ON DATABASE taskbuster_db TO myusername;
  ALTER USER myusername CREATEDB;
  ```
