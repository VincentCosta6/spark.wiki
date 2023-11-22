Creating a `DataStore` is simple. 

>NOTE: For best practice, create a `datastores` package and put all of your `DataStore` classes there, bonus points for adding another package for each `DataStore` type.

1. First create the individual object that that datastore will have multiple items for:
```java
public class PlayerState extends DataStoreItem<PlayerState> {
    @ItemKey 
    public String playerId; // the key to link this object to
    public float cash = 10000.0f;

    public static PlayerState createDefault(Player player) {
        PlayerState newState = new PlayerState();
        newState.cash = 10000.0f;
        newState.playerId = player.getUniqueId().toString();
        return newState;
    }
}
```

Thats it! You can add whatever fields you'd like, however note that they must be serializable unless you specify that the field is `transient`. Once you create a DataStoreItem, be careful of changing properties as you can break old values that are stored in a file. In the future you will be able to write migrations to bring old data store items up to date without a loss of data

2. Creating the `DataStore`:
```java
@RegisterDataStore
public class PlayerStateDataStore extends DataStore<PlayerState> {

}
```

```java
@RegisterDataStore
```

spark will scan your project for these annotations and automatically register and load your datastores once the server starts.

It will be helpful to add some methods to your datastore so its easier to use. In this case we know that these items are going to be linked to a player, so lets create some functions in the datastore that make our life easier!

```java
@RegisterDataStore
public class PlayerStateDataStore extends DataStore<PlayerState> {
    public PlayerState getByPlayer(Player player) {
        return findById(player.getUniqueId().toString());
    }

    public PlayerState getOrDefaultCreate(Player player) {
        return super.getOrDefaultCreate(
            player.getUniqueId().toString(), 
            () -> PlayerState.createDefault(player)
        );
    }

    public PlayerState getOrDefaultCreate(Player player, Supplier<PlayerState> defaultCreator) {
        return super.getOrDefaultCreate(player.getUniqueId().toString(), defaultCreator);
    }
}
```

3. Using a `DataStore`:
Using a DataStore is quite simple, this injection method will work for events, commands, services, and even other datastores:
```java
@RegisterEvents
public class PlayerMove implements Listener {
    @Inject Framework framework;
    @Inject PlayerStateDataStore playerStateDataStore;

    @EventHandler
    public void onPlayerMove(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        PlayerState playerState = playerStateDataStore.getOrDefaultCreate(player);

        framework.log(playerState.toString());
        playerState.mutate(() -> {
            playerState.magicka -= 1;
        });
    }
}
```

when your command or event are registered, spark will look at all of the `@Inject` annotations and see if it can inject the values it knows!
