# Getting Started

## Requirements

- Windows 10 or 11.
- Visual Studio 2022 with **Desktop development with C++**.
- Windows SDK and DXC.
- A Direct3D 12 GPU with Feature Level 12.0, Shader Model 6.6 and Resource Binding Tier 2.
- C++20 and an x64 target.

## Install from NuGet

```powershell
Install-Package Ldx12 -Version 0.1.0
```

The package selects `Ldx12d.lib` for Debug and `Ldx12.lib` for Release. Include the public API with:

```cpp
#include <Ldx12/Ldx12.hpp>
```

## Use with CMake FetchContent

```cmake
include(FetchContent)

FetchContent_Declare(
    Ldx12
    GIT_REPOSITORY https://github.com/alfonsmagd/LightDX12.git
    GIT_TAG main
)

FetchContent_MakeAvailable(Ldx12)
target_link_libraries(MyApplication PRIVATE Ldx12::Ldx12)
```

When Ldx12 is added as a subproject, the core library is built by default without the samples, application or tests.

## Build the repository

Run `GenerateSolution.bat`, then open `build\Ldx12.sln` in Visual Studio.

Continue with [[First Frame]]. The complete minimal application is available in [samples/Triangle](https://github.com/alfonsmagd/LightDX12/tree/version-0.2.0/samples/Triangle).
