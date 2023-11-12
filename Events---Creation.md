Events are a huge part of plugin development, and as such they should be easier to work with.

In typical plugin development you have to register the class in main, add annotations, implement Listener, and create a huge constructor to pass values through.

For the best practice create a package for all of your events. 

```java
import com.google.inject.Inject;

@RegisterEvents
public class PlayerMove implements Listener {
    @Inject Framework framework;
    @Inject PlayerStateDataStore playerStateDataStore;

    @EventHandler
    public void onPlayerMove(PlayerMoveEvent event) {
        Player player = event.getPlayer();
        PlayerState playerState = playerStateDataStore.getOrDefaultCreate(player);

        framework.log(playerState.toString());
        playerState.magicka -= 1;
    }
}

```

Two differences between old events and new:
```java
@RegisterEvents
```

spark will look throughout your project for this annotation and automatically register it as an event.

spark uses dependency injection to pass values to your auto generated events instead of using constructors