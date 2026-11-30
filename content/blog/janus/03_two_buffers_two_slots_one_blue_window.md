+++
title = "Janus: Two Buffers, Two Slots, One Blue Window"
date = 2026-11-30T22:33:00+05:30
tags = ["janus", "d3d12", "swapchain", "cpp", "barriers"]
description = "The first pixels: a flip-model swapchain, a render target view heap, per-slot command allocators, the two barriers from last time written as code, and a window that clears to blue. Concepts first."
math = false
+++

Post 02 ended with a queue and a fence that had nothing to carry. This one gives them a job. By the end there is a window, and the window is a solid dark blue.

&nbsp;

As before, the concepts come first. Two of them look alike and are not, and the whole post is really about keeping them apart.

## Concepts: a place to draw, and a label for it

### The swapchain is the pass window

Back to the restaurant. The cook (the GPU) finishes a plate and it goes to the pass window, where the guest (the display) picks it up. If there is only one plate, the cook cannot start the next dish until the guest has finished looking at this one. So there are two plates. While the guest looks at plate 0, the cook works on plate 1, and then they swap.

&nbsp;

That is a swapchain: a small ring of images, one on screen and the others being drawn into. The images are the **back buffers**, and handing a finished one over is `Present`. Janus asks for two, in the flip model (`DXGI_SWAP_EFFECT_FLIP_DISCARD`), where presenting swaps which image the display reads instead of copying pixels into it. D3D12 only supports the flip models, so there was never a choice to agonise over.

&nbsp;

One detail that surprised me when I first met it: the swapchain is created from the **queue**, not the device. `Present` is itself a piece of GPU work, so the swapchain needs to know which queue's earlier work it must wait behind. Draw on one queue, present through another, and nothing would order the two.

### A resource is not a render target until something says so

The back buffer is just memory. For the GPU to draw into it, it also needs a small record that says where the memory is, what format it holds and that it will be used as a render target. That record is a **descriptor**, and for render targets the specific kind is a render target view, an RTV.

&nbsp;

In the restaurant, the plates are the resources and the descriptors are label cards. The cook never grabs a plate directly. They read a card, and the card says which plate and how to cook onto it. The cards live in a rack, which is a **descriptor heap**.

![Two back buffers hold the pixels. Two RTV descriptors sit side by side in a heap, each describing one buffer. Descriptor i lives at the heap start plus i times the increment size.](/images/blog/janus/janus_rtv_heap.svg)

&nbsp;

Two things follow from that picture. A descriptor points at exactly one resource, so two back buffers need two descriptors. And all the cards in a heap are the same size, but that size depends on the GPU vendor, so the code asks the device for it and finds card `i` by stepping `i` cards from the start. A hardcoded number would work on one machine and corrupt descriptors on the next.

&nbsp;

RTV heaps also have a rule I will lean on later: they are never shader-visible. Only the heaps that shaders read from (constant buffers, textures, samplers) can be. That is a problem for the bindless heap, not for this one.

### Two counters that look alike and are not

Last post set up two frame slots, each with its own allocator and a saved fence value. Now there are also two back buffers. Both are "a ring of two", both go 0, 1, 0, 1, and it is very tempting to treat them as one thing. They answer different questions.

![Each frame picks a frame slot, chosen by me, which selects the command allocator and the saved fence value. It also picks a back buffer, chosen by the swapchain, which selects the image, its RTV descriptor and the barrier target.](/images/blog/janus/janus_slot_vs_buffer.svg)

&nbsp;

- The **frame slot** is bookkeeping between the CPU and the GPU. It decides which allocator I may reset, and so which fence value I must wait for first.
- The **back buffer index** is about the screen. It decides which image I draw into and so which RTV and which barrier apply. The swapchain tells me, through `GetCurrentBackBufferIndex()`, and I should ask and not assume.

&nbsp;

With two of each and plain vsync they will happen to match for now. The day they stop matching (three back buffers, or a skipped present) is the day code that treated them as one value breaks, so they stay separate from the start.

### One frame, in order

Every piece from the last two posts now has a place:

&nbsp;

1. Wait for the fence value saved in this frame's slot. If the GPU is done with that slot, this returns at once.
2. Reset that slot's allocator, then reset the command list onto it.
3. Ask the swapchain which back buffer is current.
4. Barrier: `PRESENT` to `RENDER_TARGET`, the first row of the table from post 02.
5. Clear the back buffer through its RTV.
6. Barrier: `RENDER_TARGET` to `PRESENT`, the second row.
7. Close the list and execute it on the queue.
8. Signal the fence, and save that value into the slot, so the next use of the slot knows what to wait for.
9. Present, and advance to the next slot.

&nbsp;

Step 1 comes before step 2 because the reset is only safe once the GPU has finished reading that allocator. Steps 4 and 6 are the pair that the clear sits between, and a back buffer always starts life in the `PRESENT` layout, which is why the first barrier begins there.

## The swapchain, in code

The description is short. The format and the buffer count live in the header, so the rest of the code can refer to them:

```cpp
constexpr UINT G_uiBufferCount = 2;
constexpr DXGI_FORMAT G_eFormat = DXGI_FORMAT_R8G8B8A8_UNORM;
```

&nbsp;

`Create` fills the description, asks the factory for a swapchain on the queue, and then asks the result for the newer interface, because `GetCurrentBackBufferIndex` lives there:

```cpp
DXGI_SWAP_CHAIN_DESC1 desc = {};
desc.Width = uiWidth;
desc.Height = uiHeight;
desc.Format = G_eFormat;
desc.SampleDesc.Count = 1;
desc.BufferUsage = DXGI_USAGE_RENDER_TARGET_OUTPUT;
desc.BufferCount = G_uiBufferCount;
desc.SwapEffect = DXGI_SWAP_EFFECT_FLIP_DISCARD;

IDXGISwapChain1* pSwapchain1 = nullptr;
JN_CHECK_HRESULT(Core::G_pFactory->CreateSwapChainForHwnd(Core::G_pCommandQueue, static_cast<HWND>(pHwnd), &desc, nullptr, nullptr, &pSwapchain1));
JN_CHECK_HRESULT(pSwapchain1->QueryInterface(IID_PPV_ARGS(&G_pSwapchain)));
SafeRelease(pSwapchain1);
```

&nbsp;

`SampleDesc.Count = 1` is not a choice: a flip-model swapchain cannot be multisampled itself. Anti-aliasing, when it comes, will use its own render target that gets resolved into this one. The window handle is the `HWND` from the getter in post 02, which is the reason it exists. One more line stops DXGI from handling Alt+Enter for me:

```cpp
JN_CHECK_HRESULT(Core::G_pFactory->MakeWindowAssociation(static_cast<HWND>(pHwnd), DXGI_MWA_NO_ALT_ENTER));
```

&nbsp;

If I want fullscreen, I will do it deliberately, not as a surprise.

### The heap and the views

Right after the swapchain exists, `CreateBackBufferViews` builds the rack of cards, asks for the card size, and writes one card per back buffer:

```cpp
D3D12_DESCRIPTOR_HEAP_DESC heapDesc = {};
heapDesc.Type = D3D12_DESCRIPTOR_HEAP_TYPE_RTV;
heapDesc.NumDescriptors = G_uiBufferCount;
heapDesc.Flags = D3D12_DESCRIPTOR_HEAP_FLAG_NONE; // RTV heaps are never shader-visible
JN_CHECK_HRESULT(Core::G_pDevice->CreateDescriptorHeap(&heapDesc, IID_PPV_ARGS(&G_pRtvHeap)));

G_uiRtvSize = Core::G_pDevice->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_RTV);

for (UINT i = 0; i < G_uiBufferCount; ++i)
{
    JN_CHECK_HRESULT(G_pSwapchain->GetBuffer(i, IID_PPV_ARGS(&G_pBackBuffers[i])));
    Core::G_pDevice->CreateRenderTargetView(G_pBackBuffers[i], nullptr, GetRTV(i));
}
```

&nbsp;

`GetBuffer` returns the swapchain's image `i`. The swapchain owns the memory and I hold my own reference. Passing `nullptr` as the description to `CreateRenderTargetView` means "describe it exactly as the resource is", which is the right answer for a plain back buffer. `GetRTV` is the "heap start plus `i` cards" arithmetic:

```cpp
D3D12_CPU_DESCRIPTOR_HANDLE GetRTV(UINT uiIndex)
{
    D3D12_CPU_DESCRIPTOR_HANDLE handle = G_pRtvHeap->GetCPUDescriptorHandleForHeapStart();
    handle.ptr += static_cast<SIZE_T>(uiIndex) * G_uiRtvSize;
    return handle;
}
```

&nbsp;

Teardown goes in reverse. The back buffer references must be released before the swapchain can be:

```cpp
for (UINT i = 0; i < G_uiBufferCount; ++i)
{
    SafeRelease(G_pBackBuffers[i]);
}
SafeRelease(G_pRtvHeap);

SafeRelease(G_pSwapchain);
```

## The frame, in code

### Allocators and the list

Two allocators, one per slot, and a single command list shared by both. The list can be reset the moment it is submitted. Only the allocator has to wait for the GPU, which is why there is one list and two trays:

```cpp
for (UINT i = 0; i < G_uiFrameCount; ++i)
{
    JN_CHECK_HRESULT(Core::G_pDevice->CreateCommandAllocator(D3D12_COMMAND_LIST_TYPE_DIRECT, IID_PPV_ARGS(&G_arrAllocators[i])));
}

JN_CHECK_HRESULT(Core::G_pDevice->CreateCommandList(0, D3D12_COMMAND_LIST_TYPE_DIRECT, G_arrAllocators[0], nullptr, IID_PPV_ARGS(&G_pCommandList)));
JN_CHECK_HRESULT(G_pCommandList->Close()); // lists are born open, we reset one at the start of each frame
```

&nbsp;

The list is an `ID3D12GraphicsCommandList7`, the version that has `Barrier`, and `IID_PPV_ARGS` makes the create call hand back exactly that interface. A list is born in the recording state, so it is closed straight away and reopened by the first reset. The saved fence values start at zero, meaning "this slot was never used", so the first wait on each slot passes immediately.

### The barrier helper

Both barriers from post 02 are the same call with the before and after swapped, so one helper takes a flag. The table from last time, as code:

```cpp
D3D12_TEXTURE_BARRIER barrier = {};
barrier.SyncBefore   = bToRenderTarget ? D3D12_BARRIER_SYNC_NONE            : D3D12_BARRIER_SYNC_RENDER_TARGET;
barrier.SyncAfter    = bToRenderTarget ? D3D12_BARRIER_SYNC_RENDER_TARGET   : D3D12_BARRIER_SYNC_NONE;
barrier.AccessBefore = bToRenderTarget ? D3D12_BARRIER_ACCESS_NO_ACCESS     : D3D12_BARRIER_ACCESS_RENDER_TARGET;
barrier.AccessAfter  = bToRenderTarget ? D3D12_BARRIER_ACCESS_RENDER_TARGET : D3D12_BARRIER_ACCESS_NO_ACCESS;
barrier.LayoutBefore = bToRenderTarget ? D3D12_BARRIER_LAYOUT_PRESENT       : D3D12_BARRIER_LAYOUT_RENDER_TARGET;
barrier.LayoutAfter  = bToRenderTarget ? D3D12_BARRIER_LAYOUT_RENDER_TARGET : D3D12_BARRIER_LAYOUT_PRESENT;
barrier.pResource    = pBuffer;
barrier.Subresources.IndexOrFirstMipLevel = 0xffffffff; // all subresources

D3D12_BARRIER_GROUP group = {};
group.Type             = D3D12_BARRIER_TYPE_TEXTURE;
group.NumBarriers      = 1;
group.pTextureBarriers = &barrier;
G_pCommandList->Barrier(1, &group);
```

&nbsp;

The special value `0xffffffff` for the first mip level means "every subresource", and a back buffer only has one. `Barrier` takes groups (texture, buffer or global), so a single texture barrier goes in a group of one. Reading the three fields in pairs, the rule from last time holds: *Before* describes the previous user, *After* describes the next one.

### RenderFrame

Here is the whole frame. It is the nine steps from above, almost line for line:

```cpp
const UINT uiSlot = G_uiFrameIndex;
Core::WaitForFence(G_arrFenceValues[uiSlot]); // has the GPU finished this slot's last frame?

JN_CHECK_HRESULT(G_arrAllocators[uiSlot]->Reset());
JN_CHECK_HRESULT(G_pCommandList->Reset(G_arrAllocators[uiSlot], nullptr));

const UINT uiBuffer = Swapchain::GetCurrentBackBufferIndex();
ID3D12Resource* pBackBuffer = Swapchain::GetBackBuffer(uiBuffer);

TransitionBackBuffer(pBackBuffer, true);
const float arrClearColor[4] = { 0.1f, 0.2f, 0.4f, 1.0f };
G_pCommandList->ClearRenderTargetView(Swapchain::GetRTV(uiBuffer), arrClearColor, 0, nullptr);
TransitionBackBuffer(pBackBuffer, false);

JN_CHECK_HRESULT(G_pCommandList->Close());
ID3D12CommandList* arrLists[] = { G_pCommandList };
Core::G_pCommandQueue->ExecuteCommandLists(1, arrLists);

G_arrFenceValues[uiSlot] = Core::SignalFence(); // tag the slot: "free once the GPU reaches this"
Swapchain::Present();

G_uiFrameIndex = (uiSlot + 1) % G_uiFrameCount;
```

&nbsp;

A few things worth noticing. The wait uses the value saved in the slot, not the value about to be signalled, which is the deadlock rule from last time doing its job. `ClearRenderTargetView` takes the RTV directly, so there is no `OMSetRenderTargets` yet, and no viewport or scissor either. The signal comes *before* `Present`, because `Present` can block on vsync, and I would rather the slot is tagged first. And `Present(1, 0)` means one vertical blank per frame, so the loop runs at the monitor's rate and not as fast as it can.

### The loop and the order of teardown

The main loop got one new line, after the events are polled:

```cpp
while (!window.ShouldClose())
{
    window.PollEvents();
    JN::D3D12::Frame::RenderFrame();
```

&nbsp;

And the shutdown has a strict order, because it is now the first time anything is actually in flight when the program ends:

```cpp
JN::D3D12::Core::WaitIdle();
JN::D3D12::Frame::Shutdown();
JN::D3D12::Swapchain::Destroy();
JN::D3D12::Core::Shutdown();
```

&nbsp;

`WaitIdle` first, so the GPU is not touching anything. Then the things built on top (the allocators and the list), then the swapchain, then the device layer. Release things the GPU is still using and the debug layer has plenty to say about it. This is the `WaitIdle` I wrote last time "for the day the queue has real work in it". That day is today.

## What I saw

A 1280 by 720 window, dark blue, and a clean exit. The debug layer, GPU-based validation and break-on-error were all on, and nothing fired. The live-object report at shutdown lists only the device, which is expected: the report runs while the device is still alive, so the device itself always shows up.

## What is still missing

- **No resize or minimize.** The swapchain is created once at 1280 by 720. It is never told about a new size. Resizing means draining the GPU, releasing the back buffers and their views, resizing the swapchain and making the views again, and that is the next post.
- **Vsync only.** `Present(1, 0)` is hardcoded. There is no tearing support and no way to turn vsync off.
- **One hardcoded clear colour.** It is a literal in `RenderFrame`.
- **Only one configuration tried.** Two slots and two buffers is all I have run. Three buffers, or a GPU slow enough to make the CPU wait, would show where the stalls move, and I have not looked yet.
- **The `CheckFeatureSupport` warning is still there.** The debug layer says it has been superseded by `CheckFeatureSupport1`, which takes the Agility SDK version. It is a small fix I have not made yet.
- **Infinite waits and globals.** `WaitForFence` still waits forever on a hung GPU, and everything is still a namespace-level global, both deliberate and both to be revisited.
- **No triangle.** Shaders are the phase after resizing.

&nbsp;

Next up is the window that can change size without crashing, and a proper look at what has to be released and rebuilt when it does.

## GitHub Link
[Janus repo](https://github.com/TheOrestes/Janus)
