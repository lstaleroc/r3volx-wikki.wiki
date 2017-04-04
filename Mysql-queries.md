1. Show databases

 ```
mysql> show databases;
```

2. Show tables

 ```
mysql> show tables;
```

3. Show columns in tables

 ```
mysql> describe table_name;
```

4. Disable/Enable foreign key constraint

 ```
mysql> SET FOREIGN_KEY_CHECKS=0;

mysql> SET FOREIGN_KEY_CHECKS=1;
```

5. Show grants for an user

 ```
mysql> SHOW GRANTS FOR 'user'@'domain';
```

6. Show all users

 ```
mysql> SELECT User FROM mysql.user;
```
