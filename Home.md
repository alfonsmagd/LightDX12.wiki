# Ldx12 Wiki

Ldx12 is a lightweight C++20 library for prototyping modern bindless Direct3D 12 renderers with low overhead. It removes repetitive setup while keeping command recording and submission explicit.

The project is inspired conceptually by [lightweightvk](https://github.com/corporateshark/lightweightvk), adapted to Direct3D 12 through an independent API and implementation.

## Start here

1. [[Getting Started]]
2. [[First Frame]]
3. [[Resources and Bindless]]
4. [[Command Buffers and Synchronization]]
5. [[Graphics Pipeline]]
6. [[Native Access and ImGui]]

## What Ldx12 handles

- Device, adapter and swapchain initialization.
- Bindless CBV, SRV, UAV and sampler descriptors.
- Command-list and allocator recycling.
- Resource-state transitions and GPU-safe deferred destruction.
- Graphics pipelines, render targets, depth buffers, MSAA and resolves.
- Typed handles with optional native D3D12 access.

Ldx12 is a rendering library for experiments, tools and prototypes. It is not intended to hide the rendering flow or behave as a complete game engine.

> The Wiki currently follows the `version-0.2.0` development branch.
