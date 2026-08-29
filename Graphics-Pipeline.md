# Graphics Pipeline

Ldx12 currently exposes a compact graphics pipeline built around a vertex shader and a pixel shader:

```cpp
ldx12::RenderPipelineDesc desc{};
desc.vertexShader.source = vertexShaderSource;
desc.vertexShader.profile = "vs_6_6";
desc.fragmentShader.source = pixelShaderSource;
desc.fragmentShader.profile = "ps_6_6";
desc.colorFormat = DXGI_FORMAT_R8G8B8A8_UNORM;
desc.depthFormat = DXGI_FORMAT_D32_FLOAT;

ldx12::RenderPipelineState pipeline = device.CreateRenderPipeline( desc );
```

The descriptor also controls vertex inputs, blending, rasterization, depth/stencil state, topology, attachment formats and MSAA sample count.

## Geometry pass is supported

A **geometry pass** is an application rendering stage, not a Geometry Shader. A deferred renderer can write several G-buffer attachments inside one rendering scope and change pipelines without ending the pass:

```cpp
commands.CmdBeginRendering( geometryPass, gBuffer );
commands.CmdBindRenderPipeline( opaquePipeline );
DrawOpaqueObjects();
commands.CmdBindRenderPipeline( maskedPipeline );
DrawMaskedObjects();
commands.CmdEndRendering();

commands.CmdBeginRendering( lightingPass, lightingTarget );
DrawDeferredLighting();
commands.CmdEndRendering();
```

The geometry and lighting passes use different framebuffer attachments, so each has its own `CmdBeginRendering()` and `CmdEndRendering()` pair.

## Optional shader stages

The public pipeline does not currently expose:

- Geometry Shader (`GS`).
- Hull Shader (`HS`) and Domain Shader (`DS`) for hardware tessellation.
- Mesh or Amplification Shaders.

These stages are not required for deferred rendering or ordinary indexed geometry. They can be added later without changing the basic render-pass model.

## MSAA

Set the same `sampleCount` on the render target, depth target and graphics pipeline. Render into the multisampled texture, then resolve it into the single-sample backbuffer with `CmdResolveTexture()`.
