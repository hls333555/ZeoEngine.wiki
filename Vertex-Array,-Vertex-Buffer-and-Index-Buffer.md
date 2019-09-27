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

Here's an example on how to create and use them:

```cpp
// Vertex Array
std::shared_ptr<ZeoEngine::VertexArray> VAO;
VAO.reset(ZeoEngine::VertexArray::Create());

float vertices[] = {
    -0.5f, -0.5f, 0.f, 0.8f, 0.2f, 0.8f, 1.f,
     0.5f, -0.5f, 0.f, 0.2f, 0.3f, 0.8f, 1.f,
     0.f,   0.5f, 0.f, 0.8f, 0.8f, 0.2f, 1.f
};

// Vertex Buffer
std::shared_ptr<ZeoEngine::VertexBuffer> VBO;
VBO.reset(ZeoEngine::VertexBuffer::Create(vertices, sizeof(vertices)));

// Vertex Buffer Layout
ZeoEngine::BufferLayout layout = {
    { ZeoEngine::ShaderDataType::Float3, "a_Position" },
    { ZeoEngine::ShaderDataType::Float4, "a_Color" }
};
VBO->SetLayout(layout);
VAO->AddVertexBuffer(VBO);

uint32_t indices[] = {
    0, 1, 2
};

// Index Buffer
std::shared_ptr< ZeoEngine::IndexBuffer> IBO;
IBO.reset(ZeoEngine::IndexBuffer::Create(indices, sizeof(indices) / sizeof(uint32_t)));
VAO->SetIndexBuffer(IBO);
```