## EPLL-RELEASE

1. Download **epll-release** package using HTTPS

 ```
$ curl -X GET -o RPM-GPG-KEY-lambda-epll https://lambda-linux.io/RPM-GPG-KEY-lambda-epll
```

2. Import package signing public key

 ```
$ sudo rpm --import RPM-GPG-KEY-lambda-epll
```

3. Download EPLL Release (signed) RPM package using HTTPS

 ```
$ curl -X GET -o epll-release-2016.09-1.1.ll1.noarch.rpm https://lambda-linux.io/epll-release-2016.09-1.1.ll1.noarch.rpm
```

4. Install EPLL Release RPM package

 ```
$ sudo yum -y install epll-release-2016.09-1.1.ll1.noarch.rpm
```

