# Command Buffers and Synchronization

## Normal submission

```cpp
ldx12::ICommandBuffer& commands = device.AcquireCommandBuffer();
// Record commands...
ldx12::SubmitHandle submission = device.Submit( commands, backbuffer );
```

Ldx12 recycles the underlying D3D12 command allocator and command list automatically after the submission finishes. The CPU can continue acquiring and submitting command buffers while earlier work remains on the GPU.

## Submission batches

Up to four acquired command buffers can be submitted together in array order:

```cpp
ldx12::ICommandBuffer* batch[] = { &uploadCommands, &renderCommands };
ldx12::SubmitHandle submission = device.SubmitBatch( batch, 2, backbuffer );
```

Use a batch when several command buffers form one ordered queue submission. A submission is GPU work; it is not necessarily one rendered frame.

## Waiting

```cpp
if( !device.IsReady( submission ) )
{
    device.Wait( submission );
}
```

Normal samples do not wait every frame because Ldx12 owns and recycles their internal command resources. A wait is required before the application overwrites one of its own per-frame GPU resources, such as an ImGui vertex buffer associated with a frame slot.

With three frame slots, wait only when the CPU returns to a slot whose previous submission is still pending. This allows up to three frames to be prepared without forcing the CPU and GPU to run in lockstep.
