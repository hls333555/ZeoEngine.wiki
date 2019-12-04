Here's the hierarchy:
```
└--ZeoEngine
    └--src
        └--Engine
            └--Debug
                ├--Instrumentor.h
```

Essentially how instrumentor works is that it will first create an _InstrumentationTimer_ to record executing duration and then write the time results to a json file which then can be profiled later.

## Usage
* First you need to specify a block of session you want to profile by wrapping macros like below:
```cpp
// EntryPoint.h
ZE_PROFILE_BEGIN_SESSION("Runtime", "ZeoEngineProfile_Runtime.json");
app->Run();
ZE_PROFILE_END_SESSION();
```
* Then you can add `ZE_PROFILE_FUNCTION();` **to the beginning of a function body** or add `ZE_PROFILE_SCOPE("Some useful message");` **to a scope** within which you want to profile.
* Finally, you need to compile and run the code and make sure the block you want to profile actually gets executed.
* After running the application for a while, you will see several json files in the project folder. Now all you need to do is to open a browser (Chrome or Chromium Edge is recommended) and type `chrome://tracing` for Chrome or `edge://tracing` for Chromium Edge. Then you can just drag the generated json file into the browser. After waiting a moment for it to load the data, you will see something like below. You can use WASD and left mouse button to navigate within the timeline.

![Instrumentation](https://github.com/hls333555/ZeoEngine/blob/master/images/Instrumentation.png)
