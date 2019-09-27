Here's the hierarchy of the input system in Zeo Engine:

```
└--Engine
    ├--Input.h
    ├--KeyCodes.h
    ├--MouseButtonCodes.h
└--Platform
    ├--WindowsInput.cpp
    ├--WindowsInput.h
```

The input system in Zeo Engine consists of two parts:
* **Input Event**: check [The Event Workflow](https://github.com/hls333555/ZeoEngine/wiki/The-Event-System#the-event-workflow) for more information.
* **Input Polling**: the engine provides a way for the user to query whether a certain key or mouse button is pressed or not by calling static functions like `ZeoEngine::Input::IsKeyPressed()` at any time. All available query functions are defined in **Input.h**.

As for input codes, check macros in **KeyCodes.h** and **MouseButtonCodes.h**.

For instance, if you want to query whether "H" key is pressed, do the following:

```cpp
if (ZeoEngine::Input::IsKeyPressed(ZE_KEY_H))
{
    ZE_TRACE("H key is pressed (poll)!");
}
```