# Developer Guide

## How the pieces fit together

[**Application Workflow Overview**](Application-Workflow-Overview)
- [Local Mode](Local-Mode): the converter on a cluster, rendering in Blender on the user's PC.
- [Remote Mode](Remote-Mode): the converter and the CyclesPhi renderer (`cyclesphi_space`) on clusters, Blender with the BSPACE and [BRaaS-HPC RenderEngine](https://github.com/It4innovations/braas-hpc-renderengine-addon) add-ons as the front end.

## Documentation in the repository

The [docs/](https://github.com/It4innovations/space-converter/tree/main/docs) folder holds the developer documentation:

- `SpaceConverter_Dev_Notes_Release1.md`: specification of the code base (layout, build, data model, conversion pipeline, MPI, the TCP protocol, readers, the BSPACE add-on).
- `SpaceConverter_Dev_Notes_Release2.md`: what changed since Release1 (voxel managers, particle cache, CUDA/HIP, new readers, CLI changes).
- `SpaceConverter_Code_Analysis_2026-08.md`: code review with the fix plan and its status.

## Building with optional features

All features are CMake options (default in brackets):

| Option | Purpose |
|---|---|
| `WITH_OPENVDB` [ON] | OpenVDB output (needs OpenVDB, TBB, Boost) |
| `WITH_HACC`, `WITH_IPIC3D`, `WITH_PLUTO`, `WITH_RAMSES`, `WITH_BHAC`, `WITH_FIL`, `WITH_FIL_GRACE` [OFF] | Optional readers, see [Supported Data Formats](Supported-Data-Formats). `WITH_IPIC3D`, `WITH_FIL` and `WITH_FIL_GRACE` turn on `WITH_HDF5`; `WITH_PLUTO` turns on `WITH_VTK`. |
| `GADGET_READ_ID`, `GADGET_READ_ID64` [OFF] | Read GADGET particle IDs (32 or 64 bit) |
| `WITH_NANOFLANN` [OFF] | CPU k-NN search for per-particle radii (`--nanoflann`) |
| `WITH_CUDAKDTREE` [OFF] | GPU (or host) k-NN search (`--cudakdtree`, `--cudakdtree-cpu`) |
| `WITH_GPU_CUDA` [OFF] | NVIDIA GPU conversion (`--gpu`) |
| `WITH_CUDA_AWARE_MPI`, `WITH_CUDA_MALLOCMANAGED` [OFF] | GPU-direct MPI transfers, CUDA managed memory |
| `WITH_GPU_HIP` [OFF] | AMD GPU conversion (`--gpu`) |
| `WITH_HIP_AWARE_MPI`, `WITH_HIP_MALLOCMANAGED` [OFF] | GPU-aware MPI (e.g. Cray MPICH with GTL), HIP managed memory |
| `WITH_MERIC` [OFF] | MERIC energy measurement |
| `SPACE_CONVERTER_TESTS` [ON] | Register the smoke tests with CTest |

The build also installs small tools next to `space_converter`: `nano2vdb`, `vdb2nano`, `nano2float3`, `vdb_merge`, `vdb2histo` and `vdb2png` (the last four are used by the BSPACE add-on, see [How to Use BSPACE](How-to-Use-BSPACE-Add‐on#add-on-preferences)), and a CMake package (`space_converterConfig.cmake`) that CyclesPhi uses to build `cyclesphi_space`.

## Tests

`tests/run_smoke_tests.sh` runs end-to-end tests against small synthetic datasets for every reader (argument validation, MPI consistency, the TCP protocol shared with the add-on). `tests/run_gpu_tests.sh` covers the GPU paths. See [tests/README.md](https://github.com/It4innovations/space-converter/blob/main/tests/README.md).
