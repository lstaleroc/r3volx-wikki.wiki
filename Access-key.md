## Converting _ppk_ to _pem_

1. Install **putty**

 ```
$ sudo brew install putty
```

2. Generate _pem_ from _ppk_ key

 ```
$ puttygen key.ppk -O private-openssh -o key.pem
```

3. Set the proper permissions to the generated key

 ```
$ chmod 400 key.pem
```
