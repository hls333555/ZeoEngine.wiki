Here's the hierarchy:
```
└--Engine
    └--Renderer
        ├--RenderCommand.cpp
        ├--RenderCommand.h
        ├--Renderer.cpp
        ├--Renderer.h
        ├--RendererAPI.cpp
        ├--RendererAPI.h
└--Platform
    └--OpenGL
        ├--OpenGLRendererAPI.cpp
        ├--OpenGLRendererAPI.h
```

The whole rendering stuff is initiated from `Renderer::Init()` called in the ctor of _Application_ class. Then the renderer is responsible for calling `Init()` methods on separate classes.

## _RenderCommand_ class
Basically, it is a wrapper class for dispatching rendering calls on platform basis. It is a highly abstracted class for issuing rendering calls in a generic way. It maintains the static reference to _RendererAPI_ class.

## _RendererAPI_ class
It is an interface class which is inherited by classes per rendering API and maintains the static reference to current active rendering API (OpenGL, Direct3D, Vulkan etc.). You can access current active API via the static method `Renderer::GetAPI()`. Most of its methods are called by _RenderCommand_ class. All **fundamental** rendering initialization code, which does not include vertex/index buffers generation etc., should go in the overridden method `RendererAPI::Init()`.

## _Renderer2D_ class
It is the core class dedicated for 2D rendering. All needed buffers, shaders, textures etc. are generated inside `Renderer2D::Init()`, shared objects such as _VertexArray_, _Shader_, _Texture_ etc. are stored in the static _Renderer2DStorage_ struct. `Renderer2D::DrawQuad(...)` is the exposed method to issue a draw call, which is equivalent to `Renderer::Submit(...)` of 3D renderer.

To render a whole scene, there are two main things to be considered: **environment** and **objects**. The basic rendering workflow begins with `BeginScene(...)` in which the environment including lighting, cubemap etc. and camera are set up; then all objects (meshes) are rendered with different transformations; finally, the rendering process ends in `EndScene()`.

Here's a basic example:

```cpp
while (true)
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
The current active renderer API - `RendererAPI::s_API` will decide which function to call per renderer API (OpenGL, Vulkan etc.). For instance, if current active renderer API is set to OpenGL, `OpenGLRendererAPI::DrawIndexed()` will be automatically called by that *RenderCommand* class when `Renderer::Submit()` is invoked to issue a draw call.

Here's an overview of what `Renderer::Submit()` looks like:
```cpp
void Renderer::Submit(const std::shared_ptr<Shader> shader, const std::shared_ptr<VertexArray>& vertexArray, const glm::mat4& transform)
{
    // Bind the shader
    shader->Bind();
    // Send ViewProjectionMatrix to GPU
    // The ViewProjectionMatrix is set from camera which is passed by Renderer::BeginScene()
    shader->UploadUniformMat4("u_ViewProjection", m_SceneData->ViewProjectionMatrix);
    // Send ModelMatrix to GPU
    shader->UploadUniformMat4("u_Transform", transform);

    // Bind the VAO
    vertexArray->Bind();
    // Issue a draw call
    RenderCommand::DrawIndexed(vertexArray);
}
```