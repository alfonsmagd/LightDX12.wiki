# First Frame

## 1. Initialize Ldx12

Create a Win32 window, then pass its `HWND` to the primary swapchain:

```cpp
ldx12::ContextDesc context{};
context.enableDebugLayer = true;
context.swapchainBufferCount = 3;

ldx12::SwapchainDesc swapchain{};
swapchain.window = ldx12::MakeWin32WindowHandle( hwnd );
swapchain.width = 1280;
swapchain.height = 720;
swapchain.vsync = true;

ldx12::DeviceManager& manager = ldx12::DeviceManager::Initialize( context, swapchain );
ldx12::RenderDevice& device = *manager.GetRenderDevice();
```

## 2. Record and submit a frame

```cpp
ldx12::TextureHandle backbuffer = device.GetCurrentSwapchainTexture();

ldx12::RenderPass renderPass{};
renderPass.color[ 0 ].loadOp = ldx12::LoadOp::Clear;
renderPass.color[ 0 ].clearColor = { 0.04f, 0.05f, 0.08f, 1.0f };

ldx12::Framebuffer framebuffer{};
framebuffer.color[ 0 ].texture = backbuffer;

ldx12::ICommandBuffer& commands = device.AcquireCommandBuffer();
commands.CmdBeginRendering( renderPass, framebuffer );
commands.CmdBindRenderPipeline( pipeline );
commands.CmdDraw( 3 );
commands.CmdEndRendering();

device.Submit( commands, backbuffer );
```

Passing the backbuffer to `Submit()` transitions it for presentation and presents the primary swapchain.

## 3. Shut down

```cpp
manager.WaitIdle();
pipeline = {};
ldx12::DeviceManager::ShutdownSingleton();
```

Do not call `WaitIdle()` every frame. It is intended for shutdown or exceptional synchronization points.
