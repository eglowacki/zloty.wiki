### Yaget Wiki (**Y**et **A**nother **G**ame **E**ngine **T**echnology)

* [Engineering Standards](Engineering-Standards)
* [Modules](Modules)
* [Compiler Notes](Compiler-Notes)
* [Code Snippets](Code-Snippets)
* [Data and Configuration Files](Data-and-Configuration-Files)
* [Setup Development Environment](Setup-Development-Environment)

***
Helpers:

https://ardalis.com/add-images-easily-to-github

Math Library
https://github.com/petiaccja/Mathter

Template Video
https://www.youtube.com/watch?v=MLV4IVc4SwI

***
* [Learning D3D12 from D3D11 - Alex Tardiff](https://alextardif.com/eden.html)
* [Learning DX12, detail lessons](https://www.3dgep.com/learning-directx-12-1/)
* [Free Art](https://opengameart.org/content/lasers-and-beams)
* [ImGui Styles](https://github.com/ocornut/imgui/issues/707)

* [Raymond Chen tuple tricks](https://devblogs.microsoft.com/oldnewthing/20200622-00/?p=103900/)
***
## Notes to myself:

Physical Device = IDXGIAdapter(1)

Logical Device = ID3D12Device (ID3D11Device)

Queue = ID3D12CommandQueue (ID3D11DeviceContext)

Command Pool = ID3D12CommandAllocator (ID3D11DeviceContext)

Frame Backing, Window Surface = ID3D11Texture2D (ID3D11Texture2D)

Swap Chain = IDXGISwapChain3 (IDXGISwapChain)

Frame Buffers = IDXGISwapChain3 (ID3D11RenderTargetView)

Texture = ID3D12Resource (ID3D11Texture2D)

Buffer = ID3D12Resource (ID3D11Buffer)

Shader = ID3DBlob (ID3D11VertexShader or ID3D11PixelShader)

Shader Bindings = ID3D12RootSignature (ID3D11DeviceContext::VSSetConstantBuffers(...))

Pipeline = ID3D12PipelineState (Various State Calls)

Command Buffer = ID3D12GraphicsCommandList (ID3D11DeviceContext)

Command List = ID3D12CommandList[] (ID3D11CommandList)

Fence = ID3D12Fence (ID3D11Fence)

Barriers = ID3D12Fence (ID3D11Fence)

Semaphore = HANDLE (HANDLE)

Texture Alignment = Top Left (Top Left)
