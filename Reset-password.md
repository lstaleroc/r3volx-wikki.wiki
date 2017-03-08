
1. Stop mysql server

  ```
$ sudo /usr/local/mysql/support-files/mysql.server stop
```

2. Start mysql in safe mode - no password
_(run in mysql $path)_
 ```
$ sudo ./mysqld_safe --skip-grant-tables &
```

3. Connect to Mysql _(run in mysql $path, in another terminal session)_
 ```
$ ./mysql -uroot
```

4. Set a new Mysql **root** password

 **Mysql version < 5.7**

 ```
 mysql> use mysql;
 mysql> update user set password=PASSWORD("mynewpassword") where User='root';
 mysql> flush privileges;
 mysql> quit
```

 **Mysql version >= 5.7**

 ```
 mysql> use mysql;
 mysql> UPDATE USER SET authentication_string=password('mynewpassword') WHERE user='root';
 mysql> flush privileges;
 mysql> quit
```

5. Stop Mysql server

  ```
$ sudo /usr/local/mysql/support-files/mysql.server stop
```

6. Start Mysql server

  ```
$ sudo /usr/local/mysql/support-files/mysql.server start
```

7. Log in to mysql _(run in mysql $path)_

 ```
$ ./mysql -u root -p
```
8. Finally, if is required "You must reset your password using ALTER USER statement before executing this statement."

 ```
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass';
```
 