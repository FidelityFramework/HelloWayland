# HelloWayland

A native Linux Wayland animated 3D Clef logo application written in **Clef** on the **Fidelity** framework, demonstrating one shared Pure-NTU application running identically on both CPU and AMD Radeon GPU (`gfx1151`) substrates.

[Issues](https://forge.brdpt.dev/FidelityFramework/HelloWayland/issues) | [Milestones](https://forge.brdpt.dev/FidelityFramework/HelloWayland/milestones) | [UI Composite](https://forge.brdpt.dev/FidelityFramework/UI) | [Platform](https://forge.brdpt.dev/FidelityFramework/Platform) | [Image](https://forge.brdpt.dev/FidelityFramework/Image)

## Architecture

`HelloWayland` contains zero local FFI declarations (`[<FidelityExtern>]`) and composes directly over three framework libraries:

- **`FidelityFramework/UI`**: `UI.Window`, `UI.Hosts.Linux.Bindings.Wayland`, `UI.Hosts.Linux.Bindings.Gbm`, and `UI.Hosts.Linux.Wayland` (Wayland registry, XDG Shell toplevel, compositor-paced `wl_surface.frame` callbacks, and linear `ABGR8888` GBM/DMA-BUF swapchain).
- **`FidelityFramework/Platform`**: `Platform.Viewport` (shared logical viewport contract) and `Platform.ROCm.Linux` (AMD ROCm HIP host driver, HSACO module loading, zero-copy DMA-BUF external memory import, and kernel launch for the GPU build).
- **`FidelityFramework/Image`**: `Image.Resvg.Linux` (SVG splash backdrop rasterization with CSS substrate plate selection).

Both executables share the exact same host shell (`src/Common/Host.clef`), animation curve (`src/Common/Anim.clef`), 3D Clef logo geometry (`src/Common/Model.clef`), and sphere-traced pixel definition (`src/Common/Trace.clef`). Only the `.fidproj` manifest swaps the `Fill` substrate module:

- **`HelloWayland.fidproj` (CPU)**: selects `src/Cpu/Fill.clef`, walking `Common.Trace.pixel` into the mapped GBM glyph band with zero ROCm linkage.
- **`HelloWayland.GPU.fidproj` (GPU)**: selects `src/Gpu/Fill.clef`, loading `targets/gpu/HelloWaylandKernel.hsaco` (`clef_kernel`), importing both Wayland/GBM DMA-BUF prime FDs zero-copy via `Platform.ROCm.Linux`, and dispatching one GPU thread per pixel directly into scanout memory.

## Build

```sh
# CPU build (zero ROCm dependency)
clef build HelloWayland.fidproj --no-cache

# GPU build (AMD ROCm HIP zero-copy DMA-BUF)
clef build HelloWayland.GPU.fidproj --no-cache
```

## Run

```sh
# Interactive run (close window to exit)
./build/HelloWayland
LD_LIBRARY_PATH=/opt/rocm/lib ./build/HelloWayland.GPU

# Light theme or bounded frame run
./build/HelloWayland --light-mode --frames 15
LD_LIBRARY_PATH=/opt/rocm/lib ./build/HelloWayland.GPU --light-mode --frames 120
```

## Prerequisites

- `clef` `0.7+` native toolchain
- Wayland compositor with `xdg_wm_base` and `zwp_linux_dmabuf_v1` (e.g. Hyprland, Sway)
- System libraries: `libwayland-client`, `libgbm`, `libresvg`, and `/opt/rocm/lib/libamdhip64.so` (GPU build)

## License

MIT
