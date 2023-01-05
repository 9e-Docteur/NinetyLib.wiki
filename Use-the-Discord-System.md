# Start
First go in your mod's main class, put in your class this line :

```java
Utils.Discord discord = new Utils.Discord(yourAppId, state, detail, largeImage, largeImageText);
```
This line will configure the RPC.

## Add buttons
You can add button, 2 maximums. You can add the button, like so : 
```java
Utils.Discord discord = new Utils.Discord(yourAppId, state, detail, largeImage, largeImageText, button1Text, button1url);
```
Here you have one button.

For a seconds, just add thoses : 
```java
Utils.Discord discord = new Utils.Discord(yourAppId, state, detail, largeImage, largeImageText, button1Text, button1url, button2Text, button2url);
```

## Starting the RPC
To start your RPC, go in your clientSetup function or your ClientProxy class, and add this : 
```java
private void clientSetup(final FMLClientSetupEvent event) {
        ...
        Utils.Discord.startRPC(appId);
}
```