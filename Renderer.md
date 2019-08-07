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

To render a whole scene, there are two main things to be considered: **environment** and **objects**. The basic rendering workflow begins with `Renderer::BeginScene()` in which the environment including lighting, cubemap etc. and camera are set up; then all objects (meshes) are rendered with different transformations; finally, the rendering process ends in `Renderer::BeginScene()`.

Here's a basic example:

```cpp
while (m_bRunning)
{
    RenderCommand::SetClearColor({ 1.f, 0.f, 1.f, 1.f });
    RenderCommand::Clear();

    Renderer::BeginScene();

    Renderer::Submit(m_flatColorShader, m_SquareVAO, transform);
    Renderer::Submit(m_Shader, m_VAO);

    Renderer::EndScene();
    
    // ...
}
```
The current active renderer API - `s_RendererAPI` is stored In the *RenderCommand* class as a static member that will decide which function to call per renderer API (OpenGL, Vulkan etc.). For instance, if current active renderer API is set to OpenGL, `OpenGLRendererAPI::DrawIndexed()` will be automatically called by that *RenderCommand* class when `Renderer::Submit()` is invoked to issue a draw call.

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