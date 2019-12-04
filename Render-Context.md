Here's the hierarchy:

```
└--Engine
    └--Renderer
        ├--GraphicsContext.cpp
        ├--GraphicsContext.h
└--Platform
    └--OpenGL
        ├--OpenGLContext.cpp
        ├--OpenGLContext.h
```

Render context is used to initialize context of renderer API per platform, for OpenGL, it looks something like this:
```cpp
glfwMakeContextCurrent(m_WindowHandle);
int status = gladLoadGL();
ZE_CORE_ASSERT(status, "Failed to initialize Glad!");
```
For OpenGL in Windows, here's the code to instantiate OpenGLContext in **WindowsWindow.cpp**:
```cpp
m_Context = GraphicsContext::Create(m_Window);
m_Context->Init();
```
Here, `GraphicsContext::Create(...)` is an abstracted method, see [Polymorphism in Rendering](https://github.com/hls333555/ZeoEngine/wiki/Renderer#polymorphism-in-rendering) for more information.