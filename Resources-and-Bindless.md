# Resources and Bindless

Ldx12 stores buffers, textures and samplers behind typed handles. A handle identifies the resource without exposing its ownership.

## Buffers

```cpp
ldx12::BufferDesc desc{};
desc.debugName = "Vertices";
desc.type = ldx12::BufferType::Vertex;
desc.memory = ldx12::BufferMemory::GpuLocal;
desc.size = sizeof( vertices );
desc.stride = sizeof( Vertex );
desc.initialData = vertices;

ldx12::BufferHandle vertexBuffer = device.CreateBuffer( desc );
```

- `GpuLocal` is intended for GPU-heavy data and accepts initial data during creation.
- `CpuToGpu` remains mapped and can be updated with `WriteBuffer()`.

## Textures

```cpp
ldx12::TextureDesc desc{};
desc.debugName = "Checkerboard";
desc.width = 64;
desc.height = 64;
desc.format = DXGI_FORMAT_R8G8B8A8_UNORM;
desc.usage = ldx12::TextureUsage::Sampled;
desc.data = pixels;
desc.rowPitch = 64 * 4;
desc.slicePitch = desc.rowPitch * 64;

ldx12::TextureHandle texture = device.CreateTexture( desc );
```

Texture usage declares how the resource will be used: `Sampled`, `RenderTarget`, `DepthStencil` or `UnorderedAccess`. Flags can be combined.

## Bindless indices

Ldx12 creates the required descriptor and exposes its heap index:

```cpp
uint32_t textureIndex = device.GetBindlessIndex( texture );
uint32_t bufferIndex = device.GetBindlessIndex( structuredBuffer );
uint32_t samplerIndex = device.GetSamplerIndex( sampler );
```

Pass these small indices through constants or another GPU buffer. Shader Model 6.6 shaders access the resource directly from `ResourceDescriptorHeap` or `SamplerDescriptorHeap`.

```hlsl
Texture2D<float4> texture = ResourceDescriptorHeap[gTextureIndex];
SamplerState samplerState = SamplerDescriptorHeap[gSamplerIndex];
float4 color = texture.Sample(samplerState, uv);
```

Destroying a handle invalidates it immediately for the application. Ldx12 delays the native D3D12 release until pending GPU work has completed.
