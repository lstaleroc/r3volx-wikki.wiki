## SSH

1. In order to firefox run properly is necessary to execute ssh with **X11 forwarding -X** and in some cases with **trusted X11 forwarding -Y**

 ```
$ ssh -X -i ./<private_key>.pem ec2-user@<instance_ip>
```

 or

 ```
$ ssh -Y -i ./<private_key>.pem ec2-user@<instance_ip>
```
