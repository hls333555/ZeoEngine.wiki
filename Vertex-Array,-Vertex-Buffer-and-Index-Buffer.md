Here's the hierarchy:

```
└--Engine
    └--Renderer
        ├--Buffer.cpp
        ├--Buffer.h
        ├--VertexArray.cpp
        ├--VertexArray.h
└--Platform
    └--OpenGL
        ├--OpenGLBuffer.cpp
        ├--OpenGLBuffer.h
        ├--OpenGLVertexArray.cpp
        ├--OpenGLVertexArray.h
```

The base abstract class _VertexArray_, _VertexBuffer_ and _IndexBuffer_ both have a static create function individually which will instantiate _VertexArray_, _VertexBuffer_ and _IndexBuffer_ classes based on the selected renderer API.
