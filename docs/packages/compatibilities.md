# Compatibilities

The [Compatibilities repository](https://github.com/useplx/Compatibilities)
contains optional packages that adapt graph operations or connect a compiler
backend to a runtime driver. They are selected at build time through package
dependencies and policies; they are not a replacement runtime and do not
enable a backend that was omitted when the Compiler or Runtime was built.

## Packages

| Package | Scope | Notes |
|---|---|---|
| `llvm` | IREE LLVM CPU operation support | Describes operation compatibility for the LLVM CPU target. |
| `cuda` | CUDA operation compatibility | Adds CUDA-specific graph compatibility. |
| `vulkan` | Vulkan operation compatibility | Includes portable operation support and an Attention decomposition. |
| `adreno-643` | Adreno 643 through Vulkan | Imports Vulkan compatibility and adds device-specific tiling validated for Adreno 643. |
| `qnn` | Qualcomm AI Runtime | Provides lowering, backend, and runtime-driver components; requires a separately installed QAIRT SDK. |
| WebGPU work log | WebGPU/SPIR-V compatibility experiments | Not an installable package in v1.0.0; see the [work log](https://github.com/useplx/Compatibilities/tree/main/WebGPU). |

Package presence is not hardware certification. A usable deployment needs the
compiler target, compatibility packages, and runtime driver that match the
target device. QNN additionally needs the vendor SDK and target environment.

## Select a package

Import only the packages used by the selected target. For example, an Adreno
643 deployment can compose the Adreno-specific package, which depends on the
portable Vulkan package:

```toml
[dependencies]
adreno-643 = { git = "https://github.com/useplx/Compatibilities.git", version = "v1.0.0", subdir = "Adreno643" }
```

The root project still selects its compiler and runtime device separately. See
[Devices](../notes/devices.md) for that distinction and
[Dependency resolution](../notes/package-resolution.md) for Git subdirectories.
