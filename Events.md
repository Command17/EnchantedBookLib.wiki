TODO for this page:
- [ ] explain what they are
- [X] registering events
- [X] creating custom events
- [ ] firing events

## Registering Listeners

To register listeners for events you use the `EventManager` class, it has 3 ways of registering listeners:
- Using annotated class methods
- Using class method
- Using a Consumer

### Using Annotated Class Methods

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

### Using Class Methods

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

### Using A Consumer

If don't want to do aynthing from above, you call still use Consumers by just calling `EventManager#registerListener`:
```java
EventManager.registerListener(SomeEvent.class, (event) -> {
    // Do something
})
```

## Canceling Events

If an event implements the `ICancelableEvent`, you are able to cancel it using `ICancelableEvent#setCanceled` or `ICancelableEvent#cancel`
and if you want to know if an event is canceled you can just call `ICancelableEvent#isCanceled`.

## Creating Custom Events

Events are just classes (as you might have guest), so to make a custom event just extend the `Event` class:
```java
public class YourCustomEvent extends Event {
    // Some stuff here
    // Maybe an constructor...?
}
```

And if you want your event to be cancelable, you need to implement the `ICancelableEvent` interface:
```java
public class YourCustomEvent extends Event implements ICancelableEvent {
    // Some stuff here
    // Maybe an constructor...?
}
```

