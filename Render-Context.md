Here's the hierarchy:

```
└--Engine
    └--Renderer
        ├--GraphicsContext.h
└--Platform
    └--OpenGL
        ├--OpenGLContext.cpp
        ├--OpenGLContext.h
```

Render context is used to initialize graphics API per platform, for OpenGL API, it looks like this:
```cpp
glfwMakeContextCurrent(m_WindowHandle);
int status = gladLoadGL();
HBE_CORE_ASSERT(status, "Failed to initialize Glad!");
```
For OpenGL in Windows, here's the code to instantiate OpenGLContext in **WindowsWindow.cpp**:
```cpp
m_Context = new OpenGLContext(m_Window);
m_Context->Init()
```