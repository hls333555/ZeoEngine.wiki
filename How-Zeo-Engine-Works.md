The basic engine hierarchy looks like below:

```
└--ZeoEngine
    └--src
        └--Engine
            └--Core
            └--Debug
            └--Events
            └--ImGui
            └--Renderer
        └--Platform
            └--OpenGL
            └--Windows
        ├--ZeoEngine.h
        ├--ZEpch.cpp
        ├--ZEpch.h
    └--vender
└--Sandbox
    └--Assets
        └--shaders
        └--textures
    └--src
        ├--Sandbox2D.cpp
        ├--Sandbox2D.h
        ├--SandboxApp.cpp
```

## Core Files
### Core.h
It defines a set of global macros including assertions, smart pointers etc.

### ZeoEngine.h
It contains all the needed engine header files to be included by the game project (Sandbox).

### EntryPoint.h
It, defining the `main()` function, should be included once in certain cpp file of sandbox project.

### Application.h
It defines the basic _Application_ class which is inherited by the _Sandbox_ class.

## How to Get Core Singletons
* Global _Application_:
```cpp
ZeoEngine::Application::Get();
```
* Global _Window_:
```cpp
ZeoEngine::Application::Get().GetWindow();
```
* The actual window like GLFW window (you may need to cast to certain types):
```cpp
ZeoEngine::Application::Get().GetWindow().GetNativeWindow();
```

## The Main Game Logic
When the game runs, the execution starts from the `main()` function in the EntryPoint.h. After necessary initialization, the **application** is created via instantiating the *Sandbox* class. Then its constructor will create the **window** via instantiating the *WindowsWindow* class (The actual physical window is created by _GLFW_ in an `Init()` function called when the **window** is constructed, _Glad_ is initialized there as well). Then, `Renderer::Init()` is called to initialize the renderer based on the current platform. Then, _ImGuiLayer_ is created and pushed to the **LayerStack** as an overlay for UI rendering. After that, the execution enters the while loop so that the game will keep looping to perform all updating tasks until m_bRunning becomes false.

The updating tasks mainly include:
* `layer->OnUpdate(dt)`: Performs rendering updates and gameplay updates.
* `layer->OnImGuiRender()`: Renders ImGui UI.
* `m_Window->OnUpdate()`: Performs window-based updates.

See [Renderer](https://github.com/hls333555/ZeoEngine/wiki/Renderer), [The Layer System](https://github.com/hls333555/ZeoEngine/wiki/The-Layer-System) for more details.

**Note:** All engine APIs should be wrapped in a _ZeoEngine_ namespace.