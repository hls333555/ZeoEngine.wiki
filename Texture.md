Here's the hierarchy:
```
└--Engine
    └--Renderer
        ├--Texture.cpp
        ├--Texture.h
└--Platform
    └--OpenGL
        ├--OpenGLTexture.cpp
        ├--OpenGLTexture.h
```
The base abstract class _Texture_ has several static `Create(...)` methods which will instantiate particular _Texture_ class based on current renderer API.

## Usage
Here's an example on how to generate a texture by constructing one from memory:
```cpp
// Renderer2D.cpp
// Generate a 1x1 white texture to be used by flat color
s_Data->WhiteTexture = Texture2D::Create(1, 1);
uint32_t whiteTextureData = 0xffffffff;
s_Data->WhiteTexture->SetData(&whiteTextureData, sizeof(uint32_t));
```
Here's an example on how to load a texture from disk:
```cpp
// Sandbox2D.cpp
void Sandbox2D::OnAttach()
{
    m_CheckerboardTexture = ZeoEngine::Texture2D::Create("assets/textures/Checkerboard_Alpha.png");
}
```