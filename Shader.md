Here's the hierarchy:
```
└--Engine
    └--Renderer
        ├--Shader.cpp
        ├--Shader.h
└--Platform
    └--OpenGL
        ├--OpenGLShader.cpp
        ├--OpenGLShader.h
```
The base abstract class _Shader_ has a static create function which will instantiate _Shader_ classes based on the selected renderer API.

Here's an example on how to create it:
```cpp
const std::string vertexSrc = R"(
    #version 330 core

    layout(location = 0) in vec3 a_Position;
    layout(location = 1) in vec4 a_Color;

    uniform mat4 u_ViewProjection;
    uniform mat4 u_Transform;

    out vec4 v_Color;

    void main()
    {
        v_Color = a_Color;
        gl_Position = u_ViewProjection * u_Transform * vec4(a_Position, 1.f);

    }
)";

const std::string fragmentSrc = R"(
    #version 330 core

    layout(location = 0) out vec4 color;

    in vec4 v_Color;

    void main()
    {
        color = v_Color;
    }
)";

std::shared_ptr<HBestEngine::Shader> shader;
shader.reset(HBestEngine::Shader::Create(vertexSrc, fragmentSrc));