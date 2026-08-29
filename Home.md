# Ldx12 Wiki

Ldx12 is a lightweight C++20 library for prototyping modern bindless Direct3D 12 renderers with low overhead. It removes repetitive setup while keeping command recording and submission explicit.

The project is inspired conceptually by [lightweightvk](https://github.com/corporateshark/lightweightvk), adapted to Direct3D 12 through an independent API and implementation.

## Start here

### 1. Start

- [[1.0 Getting Started|1.0-Getting-Started]]
- [[1.1 First Frame|1.1-First-Frame]]

### 2. Rendering API

- [[2.0 Resources and Bindless|2.0-Resources-and-Bindless]]
- [[2.1 Command Buffers and Synchronization|2.1-Command-Buffers-and-Synchronization]]
- [[2.2 Graphics Pipeline|2.2-Graphics-Pipeline]]

### 3. Integration and tools

- [[3.0 Native Access and ImGui|3.0-Native-Access-and-ImGui]]
- [[3.1 PIX GPU Capture|3.1-PIX-GPU-Capture]]

## What Ldx12 handles

- Device, adapter and swapchain initialization.
- Bindless CBV, SRV, UAV and sampler descriptors.
- Command-list and allocator recycling.
- Resource-state transitions and GPU-safe deferred destruction.
- Graphics pipelines, render targets, depth buffers, MSAA and resolves.
- Typed handles with optional native D3D12 access.

Ldx12 is a rendering library for experiments, tools and prototypes. It is not intended to hide the rendering flow or behave as a complete game engine.

> The Wiki currently follows the `version-0.2.0` development branch.
