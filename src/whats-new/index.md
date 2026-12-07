# What’s new in VTK

## WebGPU rendering {#web-rendering}

VTK’s WebGPU renderer can run natively on the desktop. Through Dawn, it can use Metal on macOS, Vulkan on Linux, and Direct3D 12 on Windows. The underlying graphics API depends on the build, platform, and available GPU adapter.

[Build and configure WebGPU in VTK](https://docs.vtk.org/en/latest/modules/vtk-modules/Rendering/WebGPU/README.html) · [See the native backend options](https://docs.vtk.org/en/latest/release_details/9.4/add-graphics-backend-preference-for-webgpu-rendering.html)

## Pythonic VTK {#pythonic-vtk}

Connect a reader and filter with `>>`, configure filters with keyword arguments, and access a named field through `dataset.point_data`. These idioms keep a scientific workflow readable alongside NumPy code.

[Browse Pythonic examples](https://examples.vtk.org/site/PythonicAPI/) · [Read about datasets in Python](https://www.kitware.com/datasets-are-python-objects/)

## VTK in the browser {#webassembly}

VTK.wasm brings VTK’s C++ pipelines into the browser through WebAssembly. Builds can render with WebGL or WebGPU. The available features depend on the selected build and the browser.

[Try the VTK.wasm demos](https://kitware.github.io/vtk-wasm/) · [Check feature support](https://kitware.github.io/vtk-wasm/roadmap/)

## GPU computing with Tack {#gpu-computing}

Tack is a direction under development for GPU-accelerated data processing. The opportunity is to keep fields on the device while running operations such as sampling, slicing, and calculating derived quantities.

[Follow Tack development](https://github.com/Kitware/tack)

## Release details

[Read the VTK release notes](https://docs.vtk.org/en/latest/release_details/index.html) · [Follow VTK project articles](https://www.kitware.com/tag/vtk/)
