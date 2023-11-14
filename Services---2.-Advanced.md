Some of your services may require extra objects that spark does not provide. Things such as cache stores, databases, custom datastructures, etc. Services in spark support this feature.

Take your existing service and add a constructor to it:
```java

```

At the moment spark only supports singleton services, so you can only create one service and have it shared throughout your project

Now we need to tell spark how to create these services add this to your plugin entry:

```java
public void onBeforeFrameworkRegistrations() {
    framework.registerSingletonServiceFactory(CustomService.class, () -> new CustomService(6));
}
```

Now when spark comes across a `CustomService.class` it will call your lambda to construct the service! This service will get injected like other services!