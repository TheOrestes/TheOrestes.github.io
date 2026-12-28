+++
title = "Janus: One Orange Triangle"
date = 2026-12-26T11:00:00+05:30
tags = ["janus", "d3d12", "pso", "root-signature", "hlsl", "cpp"]
description = "The first triangle: an empty root signature, one baked pipeline state object, the state that has to be set every frame, and why the vertex order matters."
math = true
+++

Post 04 left me with a compiler and two shaders that had nowhere to go. This post gives them somewhere. By the end there is an orange triangle on the blue window, which is a lot of ceremony for three corners.

## Concepts: what a draw call needs

Before the GPU can draw anything, it needs three kinds of information. What separates them is how often they change.

![The root signature and the pipeline state object are created once at startup. Viewport, scissor, render target and topology are recorded on the command list every frame.](/images/blog/janus/janus_pipeline_state.svg)

![The root signature and the pipeline state object are created once at startup. Viewport, scissor, render target and topology are recorded on the command list every frame.](/images/blog/janus/janus_pipeline_state_narrow.svg)

&nbsp;

The expensive things are built up front. The cheap things are recorded again every frame.

### The root signature is the order form

Shaders ask for resources by register: `b0`, `t0`, `s0`. The root signature says what those requests will be and how each one arrives. It is a function's parameter list, and the `SetGraphicsRoot...` calls are the arguments.

&nbsp;

In the restaurant it is the blank order form: which boxes exist, not what is written in them. My triangle asks for nothing, so the form has no boxes. It still has to exist.

### The pipeline state object is a preset

The **PSO** bundles the shaders, blending, culling and fill mode, depth settings, render target formats and more into a single object. It is one preset button on the stove, not ten separate knobs.

&nbsp;

The reason is that the GPU does not treat these as separate switches. Drivers patch blending and output conversion into the shader code itself. Older APIs let you flip each state on its own, and the driver sometimes recompiled in the middle of a draw, which showed up as hitches. D3D12 moves that cost to creation time.

&nbsp;

My rule of thumb: if it changes the machine code or the output format, it is in the PSO. If it is just numbers fed to fixed hardware, it is set on the command list.

## The root signature, in code

The description is left zeroed, which means zero parameters:

```cpp
D3D12_ROOT_SIGNATURE_DESC desc = {};

ID3DBlob* pBlob = nullptr;
ID3DBlob* pErrors = nullptr;
const HRESULT hr = D3D12SerializeRootSignature(&desc, D3D_ROOT_SIGNATURE_VERSION_1_0, &pBlob, &pErrors);
```

&nbsp;

The description is first serialized into a blob, and the device creates the object from those bytes. It will grow when bindless arrives and shaders need to be told which index to read.

## The pipeline state, in code

Both shaders are compiled, then described. Zero-initialising the description leaves blending and depth off and gives an empty input layout, so only the parts I want are filled in:

```cpp
desc.pRootSignature = G_pRootSignature;
desc.VS = { pVS->GetBufferPointer(), pVS->GetBufferSize() };
desc.PS = { pPS->GetBufferPointer(), pPS->GetBufferSize() };

desc.BlendState.RenderTarget[0].RenderTargetWriteMask = D3D12_COLOR_WRITE_ENABLE_ALL;

desc.RasterizerState.FillMode = D3D12_FILL_MODE_SOLID;
desc.RasterizerState.CullMode = D3D12_CULL_MODE_BACK;
desc.RasterizerState.FrontCounterClockwise = FALSE;
desc.RasterizerState.DepthClipEnable = TRUE;

desc.SampleMask = UINT_MAX;
desc.PrimitiveTopologyType = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE;
desc.NumRenderTargets = 1;
desc.RTVFormats[0] = Swapchain::G_eFormat;
desc.SampleDesc.Count = 1;
```

&nbsp;

Zero is not always harmless. A write mask of zero writes no colour, so it has to be set by hand. The root signature is in there because the driver needs to know how resources arrive while it is building the machine code, not later at draw time.

&nbsp;

The shader bytes are a subtlety. `D3D12_SHADER_BYTECODE` is only a pointer and a size. It owns nothing, so the blobs must stay alive until `CreateGraphicsPipelineState` returns. After that the driver has its own copy and they can be released.

## The shader

There is still no vertex buffer. The vertex shader gets a vertex number and looks up a position:

```hlsl
float4 VSMain(uint id : SV_VertexID) : SV_Position
{
    static const float2 arrPos[3] = { float2(0.0, 0.5), float2(0.5, -0.5), float2(-0.5, -0.5) };
    return float4(arrPos[id], 0.0, 1.0);
}

float4 PSMain() : SV_Target
{
    return float4(1.0, 0.5, 0.0, 1.0);
}
```

### Why the order of the corners matters

The rasterizer decides which way a triangle faces from the order of its corners on screen. With the settings above, clockwise is the front, and backs are thrown away before any pixel shading.

![The triangle's corners are numbered 0 at the top, 1 at the bottom right and 2 at the bottom left, which runs clockwise, so it is front facing. Swapping any two corners would make it counter-clockwise and it would be culled.](/images/blog/janus/janus_winding.svg)

![The triangle's corners are numbered 0 at the top, 1 at the bottom right and 2 at the bottom left, which runs clockwise, so it is front facing. Swapping any two corners would make it counter-clockwise and it would be culled.](/images/blog/janus/janus_winding_narrow.svg)

&nbsp;

If you want to check it with numbers, the signed area of the triangle tells you the order. With y pointing up, negative means clockwise:

$$A = \tfrac{1}{2}\left[(x_1 - x_0)(y_2 - y_0) - (x_2 - x_0)(y_1 - y_0)\right]$$

&nbsp;

For my three corners $A = -0.5$, so it is clockwise and it survives. Swap any two and the sign flips, and the triangle silently disappears.

## The frame, again

The clear stays. Between it and the closing barrier, there is now this:

```cpp
const D3D12_RESOURCE_DESC bbDesc = pBackBuffer->GetDesc();
const D3D12_VIEWPORT viewport = { 0.0f, 0.0f, static_cast<float>(bbDesc.Width), static_cast<float>(bbDesc.Height), 0.0f, 1.0f };
const D3D12_RECT     scissor = { 0, 0, static_cast<LONG>(bbDesc.Width), static_cast<LONG>(bbDesc.Height) };

G_pCommandList->SetPipelineState(Pipeline::GetPSO());
G_pCommandList->SetGraphicsRootSignature(Pipeline::GetRootSignature());

G_pCommandList->OMSetRenderTargets(1, &rtv, FALSE, nullptr);
G_pCommandList->RSSetViewports(1, &viewport);
G_pCommandList->RSSetScissorRects(1, &scissor);
G_pCommandList->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
G_pCommandList->DrawInstanced(3, 1, 0, 0);
```

&nbsp;

Resetting a command list clears all of this, so all of it is set again every frame. The viewport stretches the -1 to 1 space over the pixels and flips y. The scissor cuts off anything outside its rectangle. Forget the scissor and the rectangle is empty, so every pixel is cut away: a blank screen and no error.

&nbsp;

Both are sized from the back buffer itself, so the resize from post 04 needs nothing extra here. The triangle is defined relative to the window, so it stretches with it.

&nbsp;

The PSO and root signature are built in `Pipeline::Init` after the shader compiler, and the compile-and-throw-away lines in Sandbox are gone. At shutdown they are released right after `WaitIdle`.

![The Janus window: one orange triangle on the dark blue clear colour.](/images/blog/janus/janus_triangle.png)

## What is still missing

- **No vertex buffer.** Three positions live inside the shader. Real buffers and staging uploads are next.
- **No depth buffer.** With one triangle there is nothing to be in front of.
- **The root signature is empty.** It gets its first parameter when there is a texture to point at.
- **One PSO, built by hand.** A wireframe view would need a second one.
- **A broken shader stops the program.** `JN_CHECK` breaks if either compile fails.

&nbsp;

Next up is getting vertices out of the shader and into GPU memory, where they belong.

## GitHub Link
[Janus repo](https://github.com/TheOrestes/Janus)
