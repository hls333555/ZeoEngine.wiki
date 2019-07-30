Here's the hierarchy of the event system in HBestEngine:

```
└--Engine
    └--Events
        ├--ApplicationEvent.h
        ├--Event.h
        ├--KeyEvent.h
        ├--MouseEvent.h
```

Currently, events in HBestEngine are blocking, a buffered event system might be implemented in the future.

## Event.h

The *EventType* enum lists all types of events including application events, keyboard events and mouse events which are implemented in their header files respectively. The *EventCategory* enum provides a way to filter certain events, for example, you can simply use `EventCategoryMouse` rather than combining `EventType::MouseButtonPressed`, `EventType::MouseButtonReleased`, `EventType::MouseMoved` and `EventType::MouseScrolled` if you only care about mouse events. Note that each member of *EventCategory* is assigned to a bit field, which provides a way to apply multiple categories into a single event type, that's to say, having multiple bits set, you can simply mask them out to see what categories an event belongs to.