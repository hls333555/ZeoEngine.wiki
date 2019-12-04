Here's the hierarchy:
```
└--Engine
    └--Renderer
        ├--OrthographicCamera.cpp
        ├--OrthographicCamera.h
        ├--OrthographicCameraController.cpp
        ├--OrthographicCameraController.h
```

## Usage
To use the orthographic camera, simply add an _OrthographicCameraController_ to a layer and the code may look like this:
```cpp
class ExampleLayer : public ZeoEngine::Layer
{
public:
    ExampleLayer()
	: Layer("Example")
	, m_CameraController(1280.f / 720.f)
    {
	// ...
    }

    virtual void OnUpdate(ZeoEngine::DeltaTime dt) override
    {
	m_CameraController.OnUpdate(dt);
	
	ZeoEngine::RenderCommand::Clear();
	ZeoEngine::Renderer::BeginScene(m_CameraController.GetCamera());
	// ...
	ZeoEngine::Renderer::EndScene();
    }
	
    virtual void OnEvent(ZeoEngine::Event& event) override
    {
	m_CameraController.OnEvent(event);
	// ...
    }
	
private:
    ZeoEngine::OrthographicCameraController m_CameraController;
    // ...
}
```