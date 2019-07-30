## Introduction
The logging system in HBestEngine is based on [spdlog](https://github.com/gabime/spdlog) which is a fast C++ logging library. You can check the [documentation](https://github.com/gabime/spdlog/wiki) for more information.

Here's the hierarchy of the logging system in HBestEngine:

```
└--Engine
    ├--Log.cpp
    ├--Log.h
```

The default global logging format defined in `HBestEngine::Log::Init()`is something like this:

```
[13:38:25] HBE: Initialized log!
```

The engine defines two loggers for logging, one is for engine logging called `s_CoreLogger`, the other is for game logging called `s_ClientLogger`.

## Usage
All available logging functions are wrapped into various macros, you can simply log a message by calling the corresponding macro listed in the Log.h:

```cpp
// Engine logging
HBE_CORE_TRACE("Initialized log!");

int a = 5;
// Game logging
HBE_INFO("Hello! Var={0}", a);
```

**Note:** The initialization function `HBestEngine::Log::Init();` MUST be called somewhere before calling any logging macros!


