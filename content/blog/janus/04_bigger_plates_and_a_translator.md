+++
title = "Janus: Bigger Plates and a Translator in the Kitchen"
date = 2026-12-26T10:00:00+05:30
tags = ["janus", "d3d12", "dxc", "hlsl", "swapchain", "cpp"]
description = "The blue window learns to resize and minimize without complaint, and Janus picks up its own shader compiler: DXC at runtime, with validation and signing."
math = false
+++

Post 03 ended with a blue window that had one size and no intention of changing it. This post fixes that, and then teaches Janus to compile HLSL while it is running. Nothing new appears on screen. The window just stops misbehaving, and the engine gets a translator.

## Housekeeping first

A few small things went in before the real work.

&nbsp;

There is now a `CMakePresets.json`, so configuring is `cmake --preset default` and building is `cmake --build --preset debug`. Sandbox is also the Visual Studio startup project, with its working directory set to the folder of the exe, so F5 runs the thing I actually meant.

&nbsp;

Last post had a `CheckFeatureSupport` warning on its missing list. The engine's own query now goes through `ID3D12Device16::CheckFeatureSupport1`, which also takes the Agility SDK version:

```cpp
ID3D12Device16* pDevice16 = nullptr;
JN_CHECK_HRESULT(G_pDevice->QueryInterface(IID_PPV_ARGS(&pDevice16)));
JN_CHECK_HRESULT(pDevice16->CheckFeatureSupport1(
    D3D12_FEATURE_D3D12_OPTIONS12, &options12, sizeof(options12), D3D12_SDK_VERSION));
SafeRelease(pDevice16);
```

&nbsp;

The warning did not fully go away, because the runtime itself calls the old function while creating the swapchain. That is not my code to fix, so the debug callback now drops it:

```cpp
if (id == D3D12_MESSAGE_ID_DEPRECATED_API) return;
```

&nbsp;

This is a blunt filter. It hides every deprecated-API message, including one I might earn myself later.

## Concepts: changing the plates mid-service

Back to the restaurant. The swapchain is two plates going back and forth through the pass window. The plates have a fixed size. If the guest moves to a bigger table and I keep the old plates, Windows stretches the old image to fit, which looks blurry or squashed.

&nbsp;

Getting new plates has one firm rule: every old plate must be back in the kitchen first. Nobody may still be cooking on one, and nobody may still be holding one.

&nbsp;

In D3D12 words, that is four steps:

&nbsp;

1. Wait until the GPU is completely idle. Two frames can be in flight, so waiting on the current slot's fence alone would not cover both.
2. Release every back buffer reference I hold. `ResizeBuffers` has to destroy those textures, and it fails with `DXGI_ERROR_INVALID_CALL` if anyone still holds one.
3. Call `ResizeBuffers`.
4. Fetch the new buffers and write their render target views again.

&nbsp;

The descriptors do not count as holding a plate. They are label cards, plain data, so the rack of cards stays and I only rewrite what is on them.

## Resize, in code

Post 03 had one function that built the RTV heap and fetched the buffers. A resize needs only the second half, so it is now two: `CreateRtvHeap`, which runs once, and `FetchBackbuffers`, which runs every time the buffers change. Then the new part:

![Resizing in order: wait for the GPU to go idle, release both back buffer references, call ResizeBuffers, fetch the new buffers and rewrite the two RTVs. The RTV heap itself is kept.](/images/blog/janus/janus_resize.svg)

![Resizing in order: wait for the GPU to go idle, release both back buffer references, call ResizeBuffers, fetch the new buffers and rewrite the two RTVs. The RTV heap itself is kept.](/images/blog/janus/janus_resize_narrow.svg)

&nbsp;

```cpp
void Resize(UINT uiWidth, UINT uiHeight)
{
    if (uiWidth == G_uiWidth && uiHeight == G_uiHeight)
        return;

    Core::WaitIdle();  // the GPU may still be drawing into the old buffers

    for (UINT i = 0 ; i < G_uiBufferCount ; ++i)
    {
        SafeRelease(G_pBackBuffers[i]);
    }

    JN_CHECK_HRESULT(G_pSwapchain->ResizeBuffers(G_uiBufferCount, uiWidth, uiHeight, G_eFormat, 0));
    G_uiWidth = uiWidth;
    G_uiHeight = uiHeight;

    FetchBackbuffers();
    JN_LOG_DEBUG("Swapchain resized to {}x{}", uiWidth, uiHeight);
}
```

&nbsp;

The early return means the main loop can call this every frame without thinking about it. The frame code did not change at all, because slots, allocators and fence values do not care how big the picture is.

### Minimized is a size too

A minimized window is 0 by 0, and a swapchain cannot be that. So the loop asks for the size first, and if there is nothing to draw on, it goes to sleep:

```cpp
int iWidth = 0;
int iHeight = 0;
window.GetFramebufferSize(iWidth, iHeight);

if (iWidth == 0 || iHeight == 0)
{
    window.WaitEvents();
    continue;
}

JN::D3D12::Swapchain::Resize(static_cast<UINT>(iWidth), static_cast<UINT>(iHeight));
JN::D3D12::Frame::RenderFrame();
```

&nbsp;

`WaitEvents` is `glfwWaitEvents`, which blocks until the OS has something to say. Without it the loop would spin a CPU core doing nothing.

&nbsp;

Two choices here. The size is polled once per frame instead of arriving through a callback, because a callback fires in the middle of `PollEvents`, and I would rather resize at one known point. And the size is in pixels, not screen units, since the two differ on high-DPI displays and the swapchain counts pixels.

&nbsp;

I tried drag-resizing, a tall 408 by 802 sliver, maximizing to 3840 by 2137 and restoring. Each one logged its new size with no D3D12 errors. Minimize and restore I had not confirmed when I wrote my notes, so take that path as written but not proven.

## Concepts: the GPU does not read HLSL

HLSL is the recipe as I write it. The GPU driver wants it translated into an intermediate form called DXIL, which it then turns into its own machine code. The translator is DXC, the DirectX Shader Compiler.

&nbsp;

There is one more stamp. D3D12 only accepts DXIL that a validator has checked and signed. The signature says the code passed the checks and nobody changed it afterwards.

![An HLSL file in Assets is read into memory, compiled by DXC into DXIL, then checked and signed by the validator. A failure at either step logs the messages and returns nullptr.](/images/blog/janus/janus_shader_path.svg)

![An HLSL file in Assets is read into memory, compiled by DXC into DXIL, then checked and signed by the validator. A failure at either step logs the messages and returns nullptr.](/images/blog/janus/janus_shader_path_narrow.svg)

&nbsp;

I could compile shaders during the build instead. For now they compile at runtime from `Assets/`, which leaves the door open for hot reload later.

## DXC, in the build

DXC comes from a NuGet package through `FetchContent`, the same trick as the Agility SDK, pinned so every machine uses the same compiler:

```cmake
FetchContent_Declare(dxc
    URL           https://www.nuget.org/api/v2/package/Microsoft.Direct3D.DXC/1.10.2611.19
    DOWNLOAD_NAME dxc.zip)
FetchContent_MakeAvailable(dxc)
```

&nbsp;

Two traps live here. Both this package and the Agility SDK carry a `d3d12shader.h`, and the Agility copy has to win, so the DXC include path goes after it. And `dxil.dll`, which does the validating and signing, has to sit next to `dxcompiler.dll` beside the exe.

&nbsp;

The asset copy changed too. It used to run only when Sandbox relinked, so editing a shader alone copied nothing and I would have been debugging yesterday's file. It is now its own `CopyAssets` target that Sandbox depends on.

## The compiler wrapper

`Shader::Compile` takes a file, an entry point and a target such as `vs_6_6`. It reads the file and hands it to DXC with these arguments:

```cpp
const wchar_t* arrArgs[] = { L"-E", wszEntry, L"-T", wszTarget, L"-HV", L"2021", L"-Zi", L"-Od", L"-Qembed_debug" };
```

&nbsp;

That is HLSL 2021, debug information embedded in the output, and optimizations off.

&nbsp;

One thing to know about DXC: `Compile` returning success only means the call worked. Whether the shader compiled is a second question, asked through `GetStatus`. Warnings arrive in the same blob as errors, so it gets logged either way:

```cpp
HRESULT hrCompile = S_OK;
JN_CHECK_HRESULT(pResult->GetStatus(&hrCompile));

IDxcBlobUtf8* pErrors = nullptr;
pResult->GetOutput(DXC_OUT_ERRORS, IID_PPV_ARGS(&pErrors), nullptr);
LogMessages(szAssetName, pErrors, FAILED(hrCompile));
```

&nbsp;

Then validate and sign. `InPlaceEdit` lets the validator write the signature straight into the compiled blob:

```cpp
IDxcOperationResult* pValidation = nullptr;
JN_CHECK_HRESULT(G_pValidator->Validate(pObject, DxcValidatorFlags_InPlaceEdit, &pValidation));
```

&nbsp;

After an in-place edit, I assume `GetResult` may hand back nothing, in which case the original blob is the signed one. The code handles both answers, and there is a comment saying I still need to confirm which one really happens.

&nbsp;

The first customer is a tiny shader, `triangle.hlsl`, with a vertex and a pixel entry point. Sandbox compiles both, logs their sizes and throws them away. A translator with nobody to translate for, for now.

## What is still missing

- **Nothing draws.** The bytes are compiled and released. There is no root signature and no pipeline state yet.
- **Debug flags always.** `-Od` and `-Zi` are passed in every configuration, Release included.
- **No hot reload.** Shaders are read when the program asks, and only at startup.
- **Blunt message filter.** All deprecated-API messages are dropped, not just the two that come from the runtime.
- **Minimize is not confirmed.** See above.

&nbsp;

Next up, those shaders get a job: a root signature, a pipeline state object and one triangle.

## GitHub Link
[Janus repo](https://github.com/TheOrestes/Janus)
