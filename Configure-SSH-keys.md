## Configure ssh keys

1. Locate .ssh folder

 ```
$ cd ~/.ssh
```

2. Create the SSH key saving in an unique file

 ```
$ ssh-keygen -t rsa -C 'registered github email'
```

 **save it as id_rsa_newSSHKey when prompted**

3. Copy the key to your clipboard:

 ```
$ pbcopy < ~/.ssh/id_rsa_newSSHKey.pub
```

4. Add the key to your github account:
  1. Go to your Account Settings.
  2. Click “SSH Keys” then “Add SSH key”.
  3. Paste your key into the “Key” field and add a relevant title.
  4. Click “Add key” then enter your Github password to confirm.   

5. Edit config file in ~/.ssh/ **Only in mac OS**

 ```
$ nano config
```

 add the ssh key info:

 ```
Host hostname
   HostName github.com   
   User git
   IdentityFile ~/.ssh/id_rsa_newSSHKey
   ```

6. Clear currently stored identities

 ```
$ ssh-add -D
```

7. Add new key

 ```
$ ssh-add id_rsa_newSSHKey
```

8. Test to make sure new keys are stored

 ```
$ ssh-add -l
```

9. Test to make sure Github recognizes the keys _(**hostname** is the name you set to the host in the ssh config file)_
 ```
$ ssh -T hostname
```
  _"Hi **githubUsername**! You've successfully authenticated, but GitHub does not provide shell access."_
  
10. Add to the project the new remote, ssh auth url _(**hostname** is the name you set to the host in the ssh config file)_

 ```
$ git remote set-url origin 'git@hostname:githubPersonal/repository.git'
```

 _githubPersonal/repository.git is the repository .git remote_

11. Now you are ready to push

 ```
$ git push origin master
```
