# Installation Guide

SpaceConverter is a C++17 MPI application built with CMake. It needs:

- CMake 3.20 or newer and a C++17 compiler (GCC, Clang or MSVC)
- MPI (OpenMPI, MPICH, Cray MPICH, Intel MPI or Microsoft MPI) and OpenMP
- OpenVDB with TBB, Boost and Blosc. The easiest source is the set of precompiled libraries that Blender uses (`lib-linux_x64`, `lib-macos_arm64`, `lib-windows_x64`); NanoVDB and c-blosc are included as submodules.
- Optional, per reader or feature: HDF5 (iPIC3D, FIL, FIL_GRACE), VTK (PLUTO), CUDA or ROCm/HIP (GPU acceleration).

Instructions per operating system:

- [Linux Installation](Linux-Installation) (workstations and HPC clusters)
- [macOS Installation](MacOS-Installation) (Apple Silicon)
- [Windows Installation](Windows-Installation)

The repository also contains build and run scripts for the clusters the code is used on, in [`scripts/space_converter/`](https://github.com/It4innovations/space-converter/tree/main/scripts/space_converter): Karolina and Barbora (IT4Innovations), LUMI, Leonardo, Polaris and Aurora, plus macOS. They are good starting points for a new system.
