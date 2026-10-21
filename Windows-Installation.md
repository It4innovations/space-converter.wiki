# Windows Installation

These steps build SpaceConverter on Windows with Visual Studio, CMake, Microsoft MPI and the precompiled Blender libraries, optionally with CUDA (NVIDIA GPUs), HDF5 and VTK. The repository has no Windows build script; the commands below are the manual equivalent of the Linux build.

## 1. Directory layout and source

In a **x64 Native Tools Command Prompt for VS**:

```bat
mkdir %USERPROFILE%\space_converter
cd /d %USERPROFILE%\space_converter
mkdir src build install data out
cd src
git clone --recursive https://github.com/It4innovations/space-converter.git
```

Use a path without spaces (avoid `C:\Program Files`).

## 2. Prerequisites

- [CMake](https://cmake.org/) 3.20 or newer
- [Visual Studio 2019 or newer](https://visualstudio.microsoft.com/) with the C++ workload (OpenMP comes from MSVC's LLVM OpenMP runtime, `/openmp:llvm`)
- [Git](https://git-scm.com/) with [Git LFS](https://git-lfs.com)
- Microsoft MPI
- Optional: the [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) for NVIDIA GPUs (install it after Visual Studio, so that its Visual Studio integration is installed too)

### Microsoft MPI

1. Download both the runtime (`msmpisetup.exe`) and the SDK (`msmpisdk.msi`) from the [Microsoft MPI page](https://learn.microsoft.com/en-us/message-passing-interface/microsoft-mpi).
2. Install both.
3. Check the installation in a new Command Prompt: `mpiexec -help` prints the usage.

### Blender libraries (OpenVDB, TBB)

```bat
cd /d %USERPROFILE%\space_converter\install
git lfs clone -b blender-v4.5-release https://projects.blender.org/blender/lib-windows_x64.git
```

Any recent set of Blender libraries works (OpenVDB 12 for Blender 4.5, OpenVDB 13 for Blender 5.x).

### Optional: HDF5 and VTK

- **HDF5** (iPIC3D, FIL and FIL_GRACE readers): the binary package from [The HDF Group](https://www.hdfgroup.org/download-hdf5/) (e.g. `HDF5-1.14.x-win64`), unpacked to a path without spaces.
- **VTK** (PLUTO reader): a **Release** build of VTK with the modules CommonCore, CommonDataModel, IOLegacy, IOXML and IOParallelXML. A Debug VTK (library names ending in `d`, e.g. `vtkCommonCore-9.6d.lib`) cannot be used for a Release build of SpaceConverter. A minimal VTK build:

```bat
cmake -S <vtk-source> -B <vtk-build> -DBUILD_SHARED_LIBS=ON -DVTK_BUILD_TESTING=OFF -DVTK_WRAP_PYTHON=OFF ^
    -DVTK_GROUP_ENABLE_StandAlone=DONT_WANT -DVTK_GROUP_ENABLE_Rendering=NO -DVTK_GROUP_ENABLE_Imaging=DONT_WANT ^
    -DVTK_GROUP_ENABLE_Views=NO -DVTK_GROUP_ENABLE_Web=NO -DVTK_GROUP_ENABLE_Qt=NO -DVTK_GROUP_ENABLE_MPI=NO ^
    -DVTK_MODULE_ENABLE_VTK_CommonCore=YES -DVTK_MODULE_ENABLE_VTK_CommonDataModel=YES ^
    -DVTK_MODULE_ENABLE_VTK_IOLegacy=YES -DVTK_MODULE_ENABLE_VTK_IOXML=YES -DVTK_MODULE_ENABLE_VTK_IOParallelXML=YES ^
    -DCMAKE_INSTALL_PREFIX=<vtk-install>
cmake --build <vtk-build> --config Release -j 8
cmake --install <vtk-build> --config Release
```

## 3. Configure

```bat
cd /d %USERPROFILE%\space_converter
set ROOT_DIR=%CD%
set lib_dir=%ROOT_DIR%\install
set CYCLES_DIR_LIB=%lib_dir%\lib-windows_x64
set output=%ROOT_DIR%\install\space_converter

if not exist %ROOT_DIR%\build\space_converter mkdir %ROOT_DIR%\build\space_converter
cd /d %ROOT_DIR%\build\space_converter

cmake %ROOT_DIR%\src\space-converter ^
    -DTBB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\tbb\include ^
    -DOPENVDB_INCLUDE_DIRS=%CYCLES_DIR_LIB%\openvdb\include ^
    -DOPENVDB_LIBRARIES=%CYCLES_DIR_LIB%\openvdb\lib\openvdb.lib ^
    "-DTBB_LIBRARIES=%CYCLES_DIR_LIB%\tbb\lib\tbb.lib;%CYCLES_DIR_LIB%\tbb\lib\tbb12.lib" ^
    -DCMAKE_INSTALL_PREFIX=%output%
```

- `TBB_LIBRARIES` must contain `tbb12.lib`: the TBB headers request it by name (`#pragma comment(lib, "tbb12.lib")`), and the tools that do not link OpenVDB (`nano2float3`) take TBB only from this variable. Without it the link fails with `LNK1104: cannot open file 'tbb12.lib'`.
- Optional readers are enabled as on Linux (see [Linux Installation](Linux-Installation#4-configure)). Add for example:

```bat
    -DWITH_HACC=ON -DWITH_RAMSES=ON -DWITH_BHAC=ON -DWITH_NANOFLANN=ON ^
    -DWITH_IPIC3D=ON -DWITH_FIL=ON -DWITH_FIL_GRACE=ON -DHDF5_DIR=<hdf5>\cmake ^
    -DWITH_PLUTO=ON -DVTK_DIR=<vtk-install>\lib\cmake\vtk-9.6
```

- NVIDIA GPU (CUDA):

```bat
    -DWITH_GPU_CUDA=ON -DWITH_CUDAKDTREE=ON -DCMAKE_CUDA_ARCHITECTURES=75
```

  `CMAKE_CUDA_ARCHITECTURES` is the compute capability of your GPU without the dot (75 for Turing, e.g. RTX 2080 Ti; 86 for Ampere RTX 30xx; 89 for Ada RTX 40xx) or `native` for the GPU in the build machine. Without it all major architectures are built, which takes much longer.

## 4. Build and install

```bat
cmake --build . --config Release -j 8
cmake --build . --target install --config Release
```

## 5. Copy the runtime DLLs

```bat
copy %CYCLES_DIR_LIB%\openvdb\bin\openvdb.dll %output%\bin
copy %CYCLES_DIR_LIB%\tbb\bin\*.dll %output%\bin
```

With the optional readers, also copy `<hdf5>\bin\hdf5.dll` and `<vtk-install>\bin\*.dll` (or add these directories to `PATH`). Do not copy the Visual C++ runtime DLLs shipped in the HDF5 `bin` directory.

Then `mpiexec -n 4 %output%\bin\space_converter.exe -h` should print the usage (and list `--gpu` in a CUDA build). Continue with [How to Use SpaceConverter](How-to-Use-SpaceConverter).

## 6. Test (optional)

The smoke tests ([`tests/README.md`](https://github.com/It4innovations/space-converter/blob/main/tests/README.md)) and the GPU tests are bash scripts. They run in **Git Bash** when it finds:

- `mpirun`: a wrapper script in `PATH` that runs MS-MPI, e.g. `exec "/c/Program Files/Microsoft MPI/Bin/mpiexec.exe" "$@"`
- `python3`: a Python 3 interpreter (the Microsoft Store alias does not work; use a wrapper like for `mpirun`)
- `h5cc` (only for the HDF5 reader tests): a wrapper that compiles the C test generators with `cl /DH5_BUILT_AS_DYNAMIC_LIB /I<hdf5>\include ... /link <hdf5>\lib\hdf5.lib` from a Visual Studio environment

```bash
export PATH=/path/to/wrappers:<output>/bin:$PATH
SC_BIN=<output>/bin/space_converter.exe SC_OUT=<scratch dir> bash tests/run_smoke_tests.sh
SC_BIN=<output>/bin/space_converter.exe SC_OUT=<scratch dir> bash tests/run_gpu_tests.sh
```

## Notes

- To use a different Visual Studio version, pass a generator with `-G`.
- If `space_converter.exe` reports missing DLLs, check that the copied `.dll` files are in `%output%\bin`.
- A Debug build (`--config Debug`) needs `-DOPENVDB_LIBRARIES_DEBUG=...\openvdb_d.lib` and `-DTBB_LIBRARIES_DEBUG=...\tbb_debug.lib;...\tbb12_debug.lib`, and Debug builds of HDF5 and VTK.
