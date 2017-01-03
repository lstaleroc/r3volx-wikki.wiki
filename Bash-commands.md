## Bash commands

1. Compress and protect with password a file

 ```
$ zip -e 'archivename.zip' 'filetoprotect.txt'
```

2. Mount and unmount unit disks
 
 ```
$ diskutil  list mountDiks / unmountDisk
```

3. Check disks info and size

 ```
$ df -h
```

4. Check files/folders info and size

 ```
$ du -h
```

5. Eject cd disk

 ```
$ drutil eject
```

6. Burn info to cd

 ```
$ drutil burn 'path folder to burn'
```

7. Empty trash

 ```
$ sudo rm -rf ~/.Trash/*
```

8. Reload file

 ```
$ source file
```
