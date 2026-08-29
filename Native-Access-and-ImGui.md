# Native Access and ImGui

Most rendering only needs:

```cpp
#include <Ldx12/Ldx12.hpp>
```

For integrations that require native D3D12 objects, include:

```cpp
#include <Ldx12/Ldx12Native.hpp>
```

Then obtain the native view from the render device:

```cpp
ldx12::D3D12Native native = device.GetNative();
ID3D12Device* d3dDevice = native.GetDevice();
ID3D12CommandQueue* queue = native.GetCommandQueue();
```

The returned pointers are borrowed. Ldx12 retains ownership and they must not be released by the application.

## Dear ImGui

Two samples demonstrate both integration approaches:

- [ImGuiDemo](https://github.com/alfonsmagd/LightDX12/tree/version-0.2.0/samples/ImGuiDemo) renders ImGui through the Ldx12 command API and accepts `TextureHandle` directly as `ImTextureID`.
- [ImGuiDemoNative](https://github.com/alfonsmagd/LightDX12/tree/version-0.2.0/samples/ImGuiDemoNative) uses the standard native Direct3D 12 backend through `GetNative()`.

Use the Ldx12 backend when you want ImGui to share Ldx12's bindless texture indices. Use native access when integrating an existing Direct3D 12 component without adapting it to the Ldx12 command API.
