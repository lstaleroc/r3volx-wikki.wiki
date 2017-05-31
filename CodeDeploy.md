# CodeDeploy
### Environment variables from CodeDeploy hook script

Each hook cycle (Scripts) executes in different environments at different times, so each hook must be independent from other hooks. In order to access to environment variable, you must follow this steps:


1. Set the environment variables in the System environment variables (because **CodeDeploy** access the system environment variables, not the user environment variables). 

 ```
$ sudo vim /etc/environment
```

2. In the hook Script source the _**/etc/environment_ ** file.
 
 ```
$ source 
/etc/environment
```
