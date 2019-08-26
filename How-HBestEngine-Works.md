The basic engine hierarchy looks like below:

```
└--HBestEngine
    └--src
        └--Engine
            ├--Application.cpp
            ├--Application.h
            ├--Core.h
            ├--EntryPoint.h
            ├--Window.h
        └--Platform
            ├--WindowsWindow.cpp
            ├--WindowsWindow.h
        ├--HBestEngine.h 
    └--vender
└--Sandbox
    └--src
        ├--Sandbox.cpp
```

## Core.h
It defines a set of global macros including `HBE_API`, which is used to export engine classes, used by the entire engine project (HBestEngine).

## HBestEngine.h
It contains all the needed engine header files to be included by the game project (Sandbox).

## EntryPoint.h
It, defining the `main()` function, is included in the HBestEngine.h and will finally be expanded into the SandboxApp.cpp.

## Application.h
It defines the basic _Application_ class which is inherited by the _Sandbox_ class.

## How to Get Singletons
* Global _Application_:
```cpp
HBestEngine::Application::Get();
```
* Global _Window_:
```cpp
HBestEngine::Application::Get().GetWindow();
```
* The actual window like GLFW window (you may need to cast to certain types):
```cpp
HBestEngine::Application::Get().GetWindow().GetNativeWindow();
```

## The Main Game Logic
When the game runs, the execution starts from the `main()` function in the EntryPoint.h. After necessary initialization, the **application** is created via instantiating the *Sandbox* class. Then its constructor will create the **window** via instantiating the *WindowsWindow* class (The actual physical window is created by _GLFW_ in an `Init()` function called when the **window** is constructed, _Glad_ is initialized there as well). Then, `Renderer::Init()` is called to initialize the renderer based on the current platform. After that, the execution enters the while loop so that the game will keep looping to perform all updating tasks until m_bRunning becomes false.

The updating tasks include:
* Rendering: [Renderer](https://github.com/hls333555/HBest-Engine/wiki/Renderer)
* Layers: [The Layer System](https://github.com/hls333555/HBest-Engine/wiki/The-Layer-System)
* Window

**Note:** All engine APIs should be wrapped in an _HBestEngine_ namespace.