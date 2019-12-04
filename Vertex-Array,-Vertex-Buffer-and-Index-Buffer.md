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

The base abstract classes _VertexArray_, _VertexBuffer_ and _IndexBuffer_ both have a static `Create(...)` method individually which will instantiate particular _VertexArray_, _VertexBuffer_ and _IndexBuffer_ classes based on current renderer API.

## Usage
Here's an example on how to create and use them:

```cpp
// Renderer2D.cpp
s_Data->QuadVAO = VertexArray::Create();

float squareVertices[] = {
    -0.5f, -0.5f, 0.0f, 0.0f, 0.0f,
    0.5f, -0.5f, 0.0f, 1.0f, 0.0f,
    0.5f,  0.5f, 0.0f, 1.0f, 1.0f,
    -0.5f,  0.5f, 0.0f, 0.0f, 1.0f
};

Ref<VertexBuffer> squareVBO = VertexBuffer::Create(squareVertices, sizeof(squareVertices));

BufferLayout squareLayout = {
    { ShaderDataType::Float3, "a_Position" },
    { ShaderDataType::Float2, "a_TexCoord" },
};
squareVBO->SetLayout(squareLayout);
s_Data->QuadVAO->AddVertexBuffer(squareVBO);

uint32_t squareIndices[] = {
    0, 1, 2,
    2, 3, 0
};

Ref<IndexBuffer> squareIBO = IndexBuffer::Create(squareIndices, sizeof(squareIndices) / sizeof(uint32_t));
s_Data->QuadVAO->SetIndexBuffer(squareIBO);
```