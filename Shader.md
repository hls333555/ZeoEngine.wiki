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
The base abstract class _Shader_ has several static `Create(...)` methods which will instantiate particular _Shader_ class based on current renderer API.

## Usage
Here's an example on how to create it:
```cpp
// Shader sources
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

// Create shader
ZeoEngine::Ref<ZeoEngine::Shader> shader = ZeoEngine::Shader::Create(vertexSrc, fragmentSrc);
```
You can also put shader sources in a single glsl file (do not forget to add **type tokens** like below):
```glsl
// Basic Texture Shader

#type vertex
#version 330 core

layout(location = 0) in vec3 a_Position;
layout(location = 1) in vec2 a_TexCoord;

out vec2 v_TexCoord;

uniform mat4 u_ViewProjection;
uniform mat4 u_Transform;

void main()
{
    gl_Position = u_ViewProjection * u_Transform * vec4(a_Position, 1.f);
    v_TexCoord = a_TexCoord;
}

#type fragment
#version 330 core

in vec2 v_TexCoord;

layout(location = 0) out vec4 color;

uniform sampler2D u_Texture;

void main()
{
    color = texture(u_Texture, v_TexCoord);
}
```
and load it (make sure the file path matches):
```cpp
ZeoEngine::Ref<ZeoEngine::Shader> textureShader = ZeoEngine::Shader::Create("assets/shaders/Texture.glsl");
```