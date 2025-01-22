TODO for this page:
- [ ] explain what they are
- [X] registering events
- [ ] creating custom events
- [ ] firing events

## Registering Listeners

To register listeners for events you use the `EventManager` class, it has 3 ways of registering listeners:
- Using annotated class methods
- Using class method
- Using a Consumer

### Using annotated class methods

To register all annotated methods as a event listener you need to call `EventManager#registerListeners`:
```java
/* With static */
public class YourEvents {
    @EventListener
    public static void onSomeEvent(SomeEvent event) {
        // Do some stuff
    }
}

// In another class
EventManager.registerListeners(YourEvents.class)
```
```java
/* Without static */
public class YourEvents {
    @EventListener
    public void onSomeEvent(SomeEvent event) {
        // Do some stuff
    }
}

// In another class
EventManager.registerListeners(new YourEvents())
```

### Using class methods

If you don't want to annotate your methods you can use `EventManager#registerListener`:
```java
public class YourEvents {
    public static void onSomeEvent(SomeEvent event) {
        // Do some stuff
    }
}

// In another class
EventManager.registerListener(YourEvents::onSomeEvent)
```

### Using a Consumer

If don't want to do aynthing from above, you call still use Consumers by just calling `EventManager#registerListener`, like this:
```java
EventManager.registerListener(SomeEvent.class, (event) -> {
    // Do something
})
```

