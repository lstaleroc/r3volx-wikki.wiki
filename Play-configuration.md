## Play framework installation (Deprecated activator --> see [SBT](https://github.com/lstaleroc/r3volx-wikki/wiki/SBT#sbt))

1. Download play framework - activator

 [Official link](https://www.playframework.com/documentation/2.5.x/Installing)

2. In Mac OSX, to add _activator_ to the local path, edit **.bash_profile** file

 ```
$ nano $HOME/.bash_profile
```

3. Add activator path

 ```
export PATH=/path/to/activator:$PATH
```
4. General comments
 * When using WebSockets assign port for each configuration, this in order to avoid binding issues if you are deploying multiple instances of your application in the same server.

 ```
# WebSocket Initialization
akka {
  loglevel = ERROR
  actor.provider = "akka.cluster.ClusterActorRefProvider"
  remote {
    enabled-transports = ["akka.remote.netty.tcp"]
    netty.tcp {
      hostname = "127.0.0.1"
      port = 2551
    }
  }
  cluster {
    roles = ["frontend"]
    auto-down = on
  }
}
```
