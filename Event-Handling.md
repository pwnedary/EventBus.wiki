# Event Handling
Event handling is largely centered around the `Handler` interface.

## Handler
The `Handler` interface is a way for implementors to *show interest in*, and *get notified of*, certain `Event`s. Allows for the **_publish-subscribe_** pattern. A listener in **Swing**, so to speak. It defines only one method: [a design choice](#design-choices). Specifically `Handler#handle(Event)`, with a return type of **boolean**, e.g.
```java
... implements Handler ... {

@Override
public boolean handle(Event event) {
	if (event instanceof Event.Mouse) { ... }
	else
		return false;
	return true;
}
```
The rule reads:

> "Return whether you're subscribed to `event`",

 this for ease of optimization. ("Subscribed", here, only refers to the term many other *EventBuses* use.)

### Chaining of Events
Nothing major but worth noting: multiple `Event`s may be handled in the same `Handler`, most preferably via the following approach:
```java
if (event instanceof Event.Mouse) { ... }
else if (event instanceof Event.Key) { ... }
...
```

## Event
> An object thrown around the different handler instances.

An `Event` passed to an `Handler` symbolizes some action occurred.

**Creation of your own custom events** is easy, but require knowledge of the methods defined in `Event` (though most are implemented by `EventImpl` for convenience).
* `Event.cancel()` - Events come pre-packaged with the ability to cancel themselves. This'll stop the next handler(s) from receiving the `Event` (excluding the ones which already had received it) (useful when using [Groups](#group)).
* `Event.cancelled()` - Queries whether this `Event` is cancelled.
* `Event.source()` - Returns the object believed to be the cause of this `Event`, or throws an `UnsupportedOperationException`.

## Group<a name="group"></a>
Like if this wasn't powerful enough, there's also handler `Group`s. Most of the time they integrate with handlers seamlessly. See them as a **tree-structure** of `Handler`s, as that is what it essentially is. They implement `Handler` themselves, allowing you to put `Group`s in `Group`s. Their implementation of `Handler#handle(Event)` iterates downwards, calling **handle(Event)** on all its children.

They can be constructed either by `Group()` or by passing a parent group (`Group(Group)`).

Handlers and/or Groups may be added via a call to `Group#register(Handler)`. (Can also unregister using the *opposite*.)

A deactivated `Group` won't pass events by, (achieved by
```java
group.setActive(false);
```
).

`Group.focus()` will deactivate the group's siblings and activate the group itself.