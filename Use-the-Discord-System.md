# Start
First go in your mod's client proxy class or your clientSetup method and put this line :

```java
Utils.Discord.startRPC(yourAppId, state, detail, largeImage, largeImageText);
```
This line will configure the RPC.

## Add also a small image 
```java
Utils.Discord.startRPC(yourAppId, state, detail, largeImage, largeImageText, smallImage, smallImageText);
```