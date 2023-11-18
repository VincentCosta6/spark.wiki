Some of your services may require extra objects that spark does not provide. Things such as cache stores, databases, custom datastructures, etc. Not to fret, we can tell spark how to construct these more advanced services!

Take your existing service and add a constructor to it:
```java
@Service
public class CustomService {
    @Inject Framework framework;
    @Inject PlayerStateDataStore playerStore;

    int test;

    public CustomService(int test) {
        this.test = test;
    }

    public void printTestAndPlayerStateCount() {
        framework.log("hello! " + this.test);
        framework.log("PlayerStates: " + playerStore.size());
    }
}
```

At the moment spark only supports singleton services, so you can only create one service and have it shared throughout your project

Now we need to tell spark how to create these services, add this to your plugin entry:

```java
@Override
public void onBeforeFrameworkRegistrations() {
    framework.registerSingletonServiceFactory(CustomService.class, () -> new CustomService(6));
}
```

Now when spark comes across `CustomService.class` during the service registration phase, it will use your lambda to construct the service! This service will get injected like other services!