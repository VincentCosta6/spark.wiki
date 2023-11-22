`DataStores` are a concept in spark that are simply key value stores. If you want to associate multiple values with a specific player for instance, you would use a DataStore where the key is the player's unique UUID and the value is an object that contains attributes like faction, magic, money, levels, etc.

The structure would look something like this:
```json
{
    "name": "PlayerStateDataStore",
    "version": 1,
    "values": {
        "<player 1's UUID>": {
              "money": 120568,
              "faction": "squad1's UUID",
              ...
         }
    }
}
```

When an event or player command occurs. you could retrieve the information specific to that player via code like this:
```java
@Inject PlayerStateDataStore playerStore;

@EventHandler
public void onPlayerInteract(PlayerInteractEvent event) {
    Player player = event.getPlayer();

    // gets the player's specific state
    // if the player hasnt been added to the datastore yet, it will create an entry for them using the default values you specify
    PlayerState playerState = playerStore.getOrDefaultCreate(player); 

    framework.log(playerState.toString());
    playerState.mutate(() -> {
        playerState.magicka -= 1;
    });
}
```

When the server is shut down, all datastores are saved to a local file on the server. Specifically the `plugins/<your plugin name>` folder as `.store.json` files. When the server starts again, the datastores are regenerated from these files.