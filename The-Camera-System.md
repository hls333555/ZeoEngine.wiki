Here's the hierarchy:
```
└--Engine
    └--Renderer
        ├--OrthographicCamera.cpp
        ├--OrthographicCamera.h
        ├--OrthographicCameraController.cpp
        ├--OrthographicCameraController.h
```
To use the orthographic camera, simply add an _OrthographicCameraController_ to a layer and the code may look like this:
```cpp
class ExampleLayer : public HBestEngine::Layer
{
public:
    ExampleLayer()
	: Layer("Example")
	, m_CameraController(1280.f / 720.f)
    {
	// ...
    }

    virtual void OnUpdate(HBestEngine::DeltaTime dt) override
    {
	m_CameraController.OnUpdate(dt);
	
	HBestEngine::RenderCommand::Clear();
	HBestEngine::Renderer::BeginScene(m_CameraController.GetCamera());
	// ...
	HBestEngine::Renderer::EndScene();
    }
	
    virtual void OnEvent(HBestEngine::Event& event) override
    {
	m_CameraController.OnEvent(event);
	// ...
    }
	
private:
    HBestEngine::OrthographicCameraController m_CameraController;
    // ...
}
```