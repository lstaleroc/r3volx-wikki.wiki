## Users

1. Access to mysql console

 ```
$ mysql -u username -p
```

  _You will be asked to type the user password_

2. Create users and grant permissions

 ```
mysql> CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';

mysql> GRANT [type of permission] ON [database name].[table name] TO '[username]'@'localhost';

mysql> FLUSH PRIVILEGES;

```

 **Permissions:** _ALL PRIVILEGES, SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, GRANT, ALTER_ 

3. Revoke permissions
 
 ```
mysql> REVOKE [type of permission] ON [database name].[table name] FROM '[username]'@'localhost';
```
