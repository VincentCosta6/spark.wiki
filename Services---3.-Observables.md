You may want to react to data store items changing. For instance, updating a player's scoreboard which has an entry linked to their cash or mana amounts. Instead of having to manually update the scoreboard whenever you change `PlayerState`, you can have the `ScoreboardService` listen for `PlayerState` changes and automatically update the scoreboard.

For this, we can utilize the `@ObserveMutation` annotation.

> NOTE: Observables only work for services

Example:

```java
@Service
public class ScoreboardService {
    @Inject PlayerStateDataStore playerStateDataStore;

    @ObserveMutation
    private void onMutation(PlayerState state) {
        Player player = Bukkit.getPlayer(UUID.fromString(state.playerId));
        updateScoreboard(player);
    }

    @ObserveMutation
    private void onMutation(PlayerState state, PlayerState oldState) {
        Player player = Bukkit.getPlayer(UUID.fromString(state.playerId));
        updateScoreboard(player);
    }

    ... rest of implementation
}
```

In order for this function to actually fire whenever a `PlayerState` changes, youll have to update your logic that makes changes to a `PlayerState`.

Instead of directly mutating a PlayerState like:
```java
playerState.magicka -= 1;
```

Change it to this:
```java
playerState.mutate(() -> {
    playerState.magicka -= 1;
    playerState.money += 1;
});
```

This `.mutate` function tells spark that the `PlayerState` was mutated, spark looks for your `@ObserveMutation` callbacks and calls them with the object that was mutated! You can have as many `@ObserveMutation` callbacks as you want!