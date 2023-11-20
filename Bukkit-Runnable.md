You may want to create a Bukkit runnable in spark and consume your services and datastores. Heres how to do that:

1. Create a service that contains a function that creates a bukkit runnable:
```java
@Service
public class RunnableService {
    @Inject Framework framework;
    @Inject OtherService otherService;

    public void createRunnable() {
        new BukkitRunnable(){
            @Override
            public void run(){
                framework.log("Runnable log");
            }
        }.runTaskTimer(framework.plugin, 0L, 20L);
    }
}
```

2. In your plugin entry add code like this to your `onFrameworkEnable()`:
```java
@Override
public void onFrameworkEnable() {
    RunnableService service = (RunnableService) framework.serviceRegistry.getItem(RunnableService.class);

    service.createRunnable();
}
```