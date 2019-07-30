The basic engine hierarchy is like this:

```
└--HBestEngine
    └--src
        └--Engine
            ├--Application.cpp
            ├--Application.h
            ├--Core.h
            ├--EntryPoint.h
        ├--HBestEngine.h 
    └--vender
└--Sandbox
    └--src
        ├--Sandbox.cpp
```

The core.h defines a set of global macros including `HBE_API`, which is used to export engine classes, used by the entire engine project (HBestEngine).

The HBestEngine.h contains all the needed engine header files to be included by the game project (Sandbox).

The EntryPoint.h defining the `main()` function is included in the HBestEngine.h and will finally be expanded into the SandboxApp.cpp.

The Application.h defines the basic _Application_ class which is inherited by the _Sandbox_ class.

**Note:** All engine APIs should be wrapped in an _HBestEngine_ namespace.