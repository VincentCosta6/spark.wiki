Services in spark are custom objects you can create that can get injected into your commands, events, datastores, and even other services

A service is a way to centralize your logic into one object that may be shared across multiple events, commands, or really anywhere throughout your project

Creating a service is easy if you dont have a custom constructor:
```java
@Service
public class PlayerFactionService {
    
}
```

Thats it! spark will scan your project for `@Service` annotations and register them. After this process, spark will construct your service, and inject it into other services, commands, datastores, events, etc.

Example usage:
```java
@Service
public class PlayerFactionService {
    @Inject Framework framework;

    @Inject PlayerStateStore playerStore;
    @Inject FactionStore factionStore;

    public void transferPlayerToFaction(Player player, Faction newFaction) {
        factionStore.removePlayerFromFaction(player);

        factionStore.addPlayerToFaction(player, newFaction);
        playerStore.updatePlayerFaction(player, newFaction);
    }
}
```
