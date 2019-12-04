Here's the core hierarchy:
```
└--Engine
    └--Renderer
        ├--RenderCommand.cpp
        ├--RenderCommand.h
        ├--Renderer.cpp
        ├--Renderer.h
        ├--Renderer2D.cpp
        ├--Renderer2D.h
        ├--RendererAPI.cpp
        ├--RendererAPI.h
└--Platform
    └--OpenGL
        ├--OpenGLRendererAPI.cpp
        ├--OpenGLRendererAPI.h
```

The whole rendering stuff is initiated from `Renderer::Init()` called in the ctor of _Application_ class. Then the renderer is responsible for calling `Init()` methods on separate classes.

## Core Classes
### _Renderer_ class
It is the base class for rendering.

### _RenderCommand_ class
Basically, it is a wrapper class for dispatching rendering calls on platform basis. It is a highly abstracted class for issuing rendering calls in a generic way (see [Polymorphism in Rendering](https://github.com/hls333555/ZeoEngine/wiki/Renderer/#polymorphism-in-rendering)). It maintains the static reference to _RendererAPI_ class.

### _RendererAPI_ class
It is an interface class which is inherited by classes per renderer API and maintains the static reference to current active renderer API (OpenGL, Direct3D, Vulkan etc.). You can access current active renderer API via the static method `Renderer::GetAPI()`. Most of its methods are called by _RenderCommand_ class. All **fundamental** rendering initialization code, which does not include vertex/index buffers generation etc., should go in the overridden method `Init()` of its child classes.

### _Renderer2D_ class
It is the core class dedicated for 2D rendering. All needed buffers, shaders, textures etc. are generated inside `Renderer2D::Init()`, shared objects such as _VertexArray_, _Shader_, _Texture_ etc. are stored in the static _Renderer2DStorage_ struct. `Renderer2D::DrawQuad(...)` is the exposed method to issue a draw call, which is equivalent to `Renderer::Submit(...)` of 3D renderer.

## Polymorphism in Rendering
The rendering abstraction for various renderer APIs can be roughly divided into two categories:
* Static `Create()` method to instantiate an instance based on current renderer API. This way is applied to most of the creation of rendering elements (VertexBuffers, Shaders etc.).
For example:
```cpp
// RendererAPI.h
static Scope<RendererAPI> Create();
// RendererAPIl.cpp
Scope<RendererAPI> RendererAPI::Create()
{
    switch (s_API)
    {
        case RendererAPI::API::None:
            ZE_CORE_ASSERT(false, "RendererAPI is currently not supported!");
            return nullptr;
        case RendererAPI::API::OpenGL:
            return CreateScope<OpenGLRendererAPI>();
        default:
            ZE_CORE_ASSERT(false, "Unknown RendererAPI!");
            return nullptr;
    }
}
```
* Static render commands to call certain method based on current renderer API.
```cpp
// RenderCommand.h
inline static void DrawIndexed(const Ref<VertexArray>& vertexArray)
{
    // This will in turn call appropriate overridden version as s_RendererAPI is instantiated based on current renderer API
    s_RendererAPI->DrawIndexed(vertexArray);
}
```

## Rendering workflow
To render a whole scene, there are two main things to be considered: **environment** and **objects**. The basic rendering workflow begins with `BeginScene(...)` in which the environment including lighting, cubemap etc. and camera are set up; then all objects (meshes) are rendered with different transformations; finally, the rendering process ends in `EndScene()`.

Here's a basic example:

```cpp
while (true) // Certain loop function
{
    RenderCommand::SetClearColor(...);
    RenderCommand::Clear();

    Renderer::BeginScene(...);

    Renderer::Submit(...);
    Renderer::Submit(...);

    Renderer::EndScene();
    
    // ...
}
```