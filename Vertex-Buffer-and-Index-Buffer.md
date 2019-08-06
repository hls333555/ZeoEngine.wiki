Here's the hierarchy:

```
└--Engine
    └--Renderer
        ├--Buffer.cpp
        ├--Buffer.h
└--Platform
    └--OpenGL
        ├--OpenGLBuffer.cpp
        ├--OpenGLBuffer.h
```

The base abstract class _VertexBuffer_ and _IndexBuffer_ both have a static create function individually which will instantiate rendererAPI-dependent VertexBuffer and IndexBuffer based on the selected RendererAPI. You are supposed to create VBO and IBO by calling `VertexBuffer::Create()` and `IndexBuffer::Create()` respectively.
