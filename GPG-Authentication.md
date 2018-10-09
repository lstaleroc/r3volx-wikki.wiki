## GPG Authentication

1. Check for existing keys

 ```
$ gpg --list-key
```

 If there are existing keys you should see the following:

 ```
pub 2048R/6AB3587A 2013-05-23
uid xxx (gpg for xxx)
sub 2048R/64CB327A 2013-05-23
```

2. Creating a new key

 ```
$ gpg --gen-key
```

3. Set key to the current configuration

 _You should have your git **user.email** match one of the emails on your **GPG key**_

 ```
$ git config user.signingkey 6AB3587A
```

**Adding _--global_ sets to the global config**

For more details refer to [stackoverflow](http://stackoverflow.com/questions/12061645/generating-a-gpg-key-for-git-tagging)

## Common issues

### Issue
gpg: signing failed: Inappropriate ioctl for device

### Solution
```
export GPG_TTY=$(tty)
```



