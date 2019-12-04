## Introduction
Here's the hierarchy of the layer system in Zeo Engine:

```
└--Engine
    └--ImGui
        ├--ImGuiLayer.cpp
        ├--ImGuiLayer.h
    ├--Layer.cpp
    ├--Layer.h
    ├--LayerStack.cpp
    ├--LayerStack.h
```

Layers stored in an ordered list called _layer stack_ not only determine what order thing's **drawing**, but also are applicable to **events** and some update logic.

During the main game loop, each layer will be updated in the order that it is appeared in the _layer stack_ and rendering can be done here. Since the _layer stack_ is ordered, you can put layers on top of other layers which will turn draw order; also, it is very useful for overlays which are always at the end of the list so that they get rendered last, which is very important in the case of rendering a gizmo or some debug graphics which we want them to be always on top.

As for events, the order will be reverse. Consider the case that you click the mouse on a button, the first layer that should receive that event is actually the last rendered layer containing the button, if you decide to handle the event and mark it "handled", it does not need to get propagated further down the _layer stack_ into the other layers such as the 3D game world.

In general, the update process is going **forwards** through the list to render and update things (check `Application::Run()`) and going **backwards** from the topmost to handle events (check `Application::OnEvent()`).

## Current Implemented Layers
* ImGui Layer
* Sandbox2D