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

## The Event Workflow
After the **window** being created in the constructor of the *Application* class (check how engine works [here](https://github.com/hls333555/HBest-Engine/wiki/How-HBestEngine-Works)), our event callback function - `Application::OnEvent()` is passed to the created **window**. Then in `WindowsWindow::Init()` where all GLFW callbacks are set, our event callback function will get called with a certain event type as soon as a GLFW event is fired. When the callback is invoked, an *EventDispatcher* is going to be created dedicated to calling different functions based on different types of events specified by the template "T'.

```cpp
void Application::OnEvent(Event& e)
{
    EventDispatcher dispatcher(e);
    dispatcher.Dispatch<WindowCloseEvent>(std::bind(&Application::OnWindowClose, this, std::placeholders::_1));
    //...
}
```

After that, engine will iterate backwards through the _layer stack_ to handle events until a break is called if the event is handled. Check [The Layer System](https://github.com/hls333555/HBest-Engine/wiki/The-Layer-System) for more information.

![image](https://github.com/hls333555/HBest-Engine/blob/master/images/EventSystem.png)