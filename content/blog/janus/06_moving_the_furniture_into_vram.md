+++
title = "Janus: Moving the Furniture into VRAM"
date = 2026-12-28T09:00:00+05:30
tags = ["janus", "d3d12", "buffers", "d3d12ma", "cpp"]
description = "Vertices leave the shader and move into GPU memory: a staging upload, D3D12MA, an input layout, and an indexed quad coloured by its own UVs."
math = false
+++

Post 05 ended with a triangle whose corners were written inside the shader. That is fine for three points and hopeless for a mesh. This time the vertices live in GPU memory, and the triangle gets a second half.

## Concepts: two kinds of memory

A discrete GPU has its own memory, VRAM, and it is very fast. The CPU cannot write to it directly. Whatever I want the GPU to use either crosses the PCIe bus, or stays in system memory and gets read across that bus.

![The CPU writes into an UPLOAD heap. The GPU reads across the slow PCIe bus from there, and reads its own DEFAULT heap in VRAM over a much wider path.](/images/blog/janus/janus_two_memories.svg)

![The CPU writes into an UPLOAD heap. The GPU reads across the slow PCIe bus from there, and reads its own DEFAULT heap in VRAM over a much wider path.](/images/blog/janus/janus_two_memories_narrow.svg)

&nbsp;

D3D12 names the two places I care about:

- **UPLOAD:** the CPU can map it and write. The GPU reads it over PCIe.
- **DEFAULT:** the CPU cannot touch it. The GPU reads it fast.

&nbsp;

My old engine put every vertex and index buffer in UPLOAD heaps. It worked, and the GPU fetched the same unchanged geometry across the bus every single frame. Static data belongs in DEFAULT.

### The staging upload

So the data takes two hops. The CPU writes it into a temporary UPLOAD buffer, the **staging** buffer, and then asks the GPU to copy it into the DEFAULT buffer.

&nbsp;

The catch is the word "asks". `CopyBufferRegion` only records a command. The copy happens later, on the GPU's timeline, so the staging buffer has to stay alive until a fence says the copy is done. It is the shader blob lesson from post 05 again, with a longer delay.

![A timeline. The CPU fills the staging buffer, records and submits the copy, then waits. The GPU performs the copy later. Only after the fence is reached is the staging buffer released.](/images/blog/janus/janus_staging_upload.svg)

![A timeline. The CPU fills the staging buffer, records and submits the copy, then waits. The GPU performs the copy later. Only after the fence is reached is the staging buffer released.](/images/blog/janus/janus_staging_upload_narrow.svg)

## Who hands out the memory

A buffer has to live in a heap. The simple route is a committed resource, where every buffer gets a heap of its own. The thrifty route is to allocate a big heap and place many buffers inside it, which means tracking offsets and alignment yourself.

&nbsp;

I did not want to write that. [D3D12MA](https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator), the allocator from GPUOpen, does it for me. It arrives through `FetchContent`, pinned to `v3.3.1`, and is pointed at my Agility SDK so it sees the same `d3d12.h` as the engine:

```cmake
set(D3D12MA_AGILITY_SDK_DIRECTORY ${agility_SOURCE_DIR} CACHE STRING "" FORCE)
FetchContent_Declare(d3d12ma
    GIT_REPOSITORY https://github.com/GPUOpen-LibrariesAndSDKs/D3D12MemoryAllocator.git
    GIT_TAG        v3.3.1
    GIT_SHALLOW    TRUE)
FetchContent_MakeAvailable(d3d12ma)
```

&nbsp;

There is one allocator for the device, created in `Core::Init` while the adapter is still in hand:

```cpp
D3D12MA::ALLOCATOR_DESC allocatorDesc = {};
allocatorDesc.Flags = D3D12MA_RECOMMENDED_ALLOCATOR_FLAGS;
allocatorDesc.pDevice = G_pDevice;
allocatorDesc.pAdapter = pAdapter;
JN_CHECK_HRESULT(D3D12MA::CreateAllocator(&allocatorDesc, &G_pAllocator));
```

## The upload, in code

All of this lives in a new pair of files, `Geometry.h` and `Geometry.cpp`. `Init` creates the two final buffers in DEFAULT, then one staging buffer big enough for both, and writes the vertices followed by the indices:

```cpp
const D3D12_RANGE noRead = { 0, 0 };
UINT8* pMapped = nullptr;
JN_CHECK_HRESULT(pStaging->GetResource()->Map(0, &noRead, reinterpret_cast<void**>(&pMapped)));
memcpy(pMapped, G_arrVertices, sizeof(G_arrVertices));
memcpy(pMapped + sizeof(G_arrVertices), G_arrIndices, sizeof(G_arrIndices));
pStaging->GetResource()->Unmap(0, nullptr);
```

&nbsp;

The empty read range says I will not read anything back. Upload memory is write-combined: writes stream out quickly, reads are painfully slow.

&nbsp;

Then a throwaway command allocator and list record the two copies:

```cpp
pList->CopyBufferRegion(G_pVertexBuffer->GetResource(), 0, pStaging->GetResource(), 0, sizeof(G_arrVertices));
pList->CopyBufferRegion(G_pIndexBuffer->GetResource(), 0, pStaging->GetResource(), sizeof(G_arrVertices), sizeof(G_arrIndices));
```

&nbsp;

A barrier follows, so that vertex and index fetch see what the copy wrote. Buffers have no layout, so only sync and access change:

```cpp
barrier.SyncBefore = D3D12_BARRIER_SYNC_COPY;
barrier.AccessBefore = D3D12_BARRIER_ACCESS_COPY_DEST;
barrier.SyncAfter = eSync;
barrier.AccessAfter = eAccess;
barrier.pResource = pBuffer;
barrier.Size = UINT64_MAX;
```

&nbsp;

Submit, `WaitIdle`, and only then release the list, the allocator and the staging buffer. Waiting for the whole GPU is heavy-handed, but this runs once, before the first frame.

## Describing the bytes

A buffer is just bytes. The GPU has to be told where each vertex starts and what is inside it.

![A vertex is 20 bytes: 12 bytes of position at offset 0 and 8 bytes of UV at offset 12. The next vertex starts at byte 20.](/images/blog/janus/janus_vertex_bytes.svg)

![A vertex is 20 bytes: 12 bytes of position at offset 0 and 8 bytes of UV at offset 12. The next vertex starts at byte 20.](/images/blog/janus/janus_vertex_bytes_narrow.svg)

&nbsp;

The description comes in two parts. The **input layout** says what the fields are, and it is baked into the PSO because it changes how vertex fetch is compiled:

```cpp
const D3D12_INPUT_ELEMENT_DESC arrLayout[] =
{
    { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, offsetof(Geometry::Vertex, position), D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
    { "TEXCOORD", 0, DXGI_FORMAT_R32G32_FLOAT, 0, offsetof(Geometry::Vertex, uv), D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
};
```

&nbsp;

The empty root signature also needs one flag now, `ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT`, or the PSO will not be created.

&nbsp;

The **buffer views** say where the bytes are. They are only an address, a size and a stride or format, so they are set on the command list:

```cpp
const D3D12_VERTEX_BUFFER_VIEW vbv = { G_pVertexBuffer->GetResource()->GetGPUVirtualAddress(), sizeof(G_arrVertices), sizeof(Vertex) };
const D3D12_INDEX_BUFFER_VIEW  ibv = { G_pIndexBuffer->GetResource()->GetGPUVirtualAddress(), sizeof(G_arrIndices), DXGI_FORMAT_R16_UINT };

pCommandList->IASetVertexBuffers(0, 1, &vbv);
pCommandList->IASetIndexBuffer(&ibv);
pCommandList->DrawIndexedInstanced(_countof(G_arrIndices), 1, 0, 0, 0);
```

## Indices: a quad from four corners

A quad is two triangles, which is six corners, but only four different ones. An index buffer lets me store each vertex once and then list which to use:

![The index list 0, 1, 2, 0, 2, 3 builds a quad. The first three indices make the upper right triangle and the last three the lower left one.](/images/blog/janus/janus_indexed_quad.svg)

![The index list 0, 1, 2, 0, 2, 3 builds a quad. The first three indices make the upper right triangle and the last three the lower left one.](/images/blog/janus/janus_indexed_quad_narrow.svg)

&nbsp;

At 20 bytes a vertex, six loose vertices are 120 bytes. Four vertices and six 16-bit indices are 92. That is a small win here and a large one on a real mesh, where a vertex is shared by around six triangles. The GPU can also reuse a vertex it has just shaded.

&nbsp;

Both triangles are listed clockwise, so both survive the back-face culling from post 05.

## The shader

The vertex shader no longer invents positions. It receives them, and passes the UV along for the pixel shader to use as a colour:

```hlsl
VSOutput VSMain(VSInput input)
{
    VSOutput output;
    output.position = float4(input.position, 1.0);
    output.uv = input.uv;
    return output;
}

float4 PSMain(VSOutput input) : SV_Target
{
    return float4(input.uv, 0.0, 1.0);
}
```

&nbsp;

Red is `u` and green is `v`, so the quad should run from black at the top left to red at the top right, yellow at the bottom right and green at the bottom left.

![The Janus window: a quad coloured by its UVs, black at the top left, red at the top right, yellow at the bottom right and green at the bottom left.](/images/blog/janus/janus_colored_quad.png)

## What is still missing

- **One hardcoded quad.** The vertices and indices are arrays in `Geometry.cpp`.
- **A blocking upload.** `WaitIdle` is fine once at startup, not while frames are running.
- **No depth buffer.** Nothing overlaps yet.
- **The layout is kept in step by hand.** The `Vertex` struct, the input layout and the HLSL struct must agree.
- **The shader is still called `triangle.hlsl`.** It now draws a quad.

&nbsp;

Next up is a depth buffer, so that nearer things can hide farther ones.

## GitHub Link
[Janus repo](https://github.com/TheOrestes/Janus)
