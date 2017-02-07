
1. Stop mysql server

  ```
$ sudo /usr/local/mysql/support-files/mysql.server stop
```

2. Start mysql in safe mode - no password
 __(run in mysql path)__
 ```
$ sudo ./mysqld_safe --skip-grant-tables &
```

3. Connect to Mysql
 __(run in mysql path)__
 ```
$ ./mysql -uroot
```

4. Set a new Mysql **root** password

__Mysql version < 5.7__

 ```
 mysql> use mysql;
 mysql> update user set password=PASSWORD("mynewpassword") where User='root';
 mysql> flush privileges;
 mysql> quit
```

 __Mysql version >= 5.7__

 ```
 mysql> use mysql;
 mysql> update user set authentication_string=password('mynewpassword') where user='root';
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

7. Log in to mysql 
 __(run in mysql path)__
 ```
$ mysql -u root -p
```
